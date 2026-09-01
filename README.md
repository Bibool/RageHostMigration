# Rage Host Migration

A P2P host migration plugin, so a match carries on when the host quits, crashes or drops, instead of dumping everyone in the main menu.

---

It's part of the family of tools developed and used for my own project, Voidstar.

Other tools;

* https://github.com/Bibool/RageSettings
* https://github.com/Bibool/RageStringTableTools

## Requirements

* UE5.7, but should support other 5.x versions.
* IDE, I don't include binaries so you'll have to compile yourself.
* An OnlineSubsystem that gives you a connect address per client. Steam, or IP for LAN/PIE.
* Basic UE knowledge, replication especially.

## Install

Drop it in your plugins, enable it and add `RageHostMigration` to your module's dependencies.

CommonLoadingScreen is optional. If it is used, the loading screen stays up for the whole migration.

## Usage

While the host is alive, every client caches what it would need to take over. When the host drops, the next one in line opens a listen server with that cache and everyone else travels to it.

### Configuration

The plugin is preconfigured to work, but to customize it to your needs, go to Toolbar -> Project Settings -> Game -> Rage - Host Migration Settings

### Useful headers to check

* `RageHostMigrationSubsystem.h` -> the main one. Snapshots, candidates, local player and delegates.
* `RageOnlineSession.h` -> catches the disconnect before the engine sends you to the menu.
* `RageHostMigrationBridge.h` -> optional but recommended interface for your GameInstance, to tell the player what's going on and sort out the online session.
* `RageMigrationCandidate.h` -> who can host next.
* `RageHostMigrationStatics.h` -> the URL option that tells you a match was migrated.
* `RageStatsSerialization.h` -> how your snapshots are turned into bytes.

### Setup

The snippets are based on my own project, you'd implement these in your own classes.

Return the `URageOnlineSession` in the GameInstance. It's the single most important step, else engine takes over and kicks everyone out.

```cpp
TSubclassOf<UOnlineSession> URageGameInstance::GetOnlineSessionClass()
{
    return URageOnlineSession::StaticClass();
}
```

Keep a replicated `TArray<FRageMigrationCandidate>` on your GameState and add each player in `PostLogin`, using the address of their server side NetConnection. Order matters; index 0 is the host, 1 is the successor, the rest are fallbacks. Mirror the list into the subsystem from both the server's setter and the client's `OnRep`.

```cpp
void ARageGameState::MirrorMigrationCandidatesToSubsystem()
{
    if (URageHostMigrationSubsystem* HostMigrationSubsystem = URageHostMigrationSubsystem::Get(this))
    {
        HostMigrationSubsystem->CacheMigrationCandidates(MigrationCandidates);
        HostMigrationSubsystem->SetOriginalHostAddress(
            MigrationCandidates.IsValidIndex(0) ? MigrationCandidates[0].ConnectAddress : FString());
    }
}
```

Any unregistered machines will not be considered as a host.

```cpp
HostMigrationSubsystem->RegisterLocalPlayer(RagePlayerState->GetUniqueId());
```

The new host opens the level with `?migrated=1`, so you know to restore instead of starting fresh.

```cpp
void ARageGameMode::InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage)
{
    Super::InitGame(MapName, Options, ErrorMessage);

    bIsMigratedMatch = UGameplayStatics::HasOption(Options, FRageHostMigrationStatics::MigratedKey);
}
```

Then give the cached candidate list back to your GameState before anyone logs in. Player snapshots are thrown away for anyone who drops off the list, so you don't want to start from an empty one.

```cpp
void ARageGameMode::InitGameState()
{
    Super::InitGameState();

    ARageGameState* RageGameState = GetGameState<ARageGameState>();
    const URageHostMigrationSubsystem* HostMigrationSubsystem = URageHostMigrationSubsystem::Get(this);

    if (bIsMigratedMatch && RageGameState && HostMigrationSubsystem)
    {
        // Sets the replicated array and mirrors it, as above.
        RageGameState->ApplyMigrationCandidatesSnapshot(HostMigrationSubsystem->GetCachedMigrationCandidates());
    }
}
```

### Storing snapshots

Anything you want to keep goes in a `USTRUCT`. Only `UPROPERTY` members are saved, and there's one slot per struct type. Don't store pointers to spawned actors, they won't be the same actors on the new host.

```cpp
USTRUCT()
struct FRagePlayerStatsSnapshot
{
    GENERATED_BODY()

    UPROPERTY()
    int32 Kills = 0;

    UPROPERTY()
    int32 Deaths = 0;
};
```

Any machine could end up hosting, so store on all of them, e.g. from your `OnRep`s (and on the server too).

```cpp
// Per player
URageHostMigrationSubsystem::CaptureExtraPlayerStats(this, GetUniqueId(), FRagePlayerStatsSnapshot{.Kills = Kills, .Deaths = Deaths});

// Match wide
URageHostMigrationSubsystem::CaptureExtraMatchStats(this, BuildMatchStatsSnapshot());
```

For things that only matter the moment the host leaves, like positions, store from `HostMigrationStartedDelegate` instead of on tick.

```cpp
// In BeginPlay. HandleHostMigrationStarted needs to be a UFUNCTION().
HostMigrationSubsystem->HostMigrationStartedDelegate.AddDynamic(this, &ARagePlayerShipPawn::HandleHostMigrationStarted);

void ARagePlayerShipPawn::HandleHostMigrationStarted()
{
    // Local pawn only, so this brings back the position of whoever ends up hosting.
    if (IsLocallyControlled() && GetPlayerState())
    {
        URageHostMigrationSubsystem::CaptureExtraPlayerStats<FRagePlayerTransformSnapshot>(
            this, GetPlayerState()->GetUniqueId(), {GetActorLocation(), GetActorRotation()});
    }
}
```

Same goes for match timers. Store the time remaining rather than a deadline, as the new host's clock starts from zero, and refresh it from this delegate.

### Restoring snapshots

Only restore in a migrated match. The cache lives on the GameInstance, so it carries over between matches.

```cpp
// Match wide, once, in StartPlay
FRageMatchStatsSnapshot RestoredMatch;
if (bIsMigratedMatch && URageHostMigrationSubsystem::TryRestoreExtraMatchStats(this, RestoredMatch))
{
    RageGameState->ApplyMatchStatsSnapshot(RestoredMatch);
}

// Per player, in PostLogin, as each one rejoins
FRagePlayerStatsSnapshot RestoredStats;
if (bIsMigratedMatch && URageHostMigrationSubsystem::TryRestoreExtraPlayerStats(this, RagePlayerState->GetUniqueId(), RestoredStats))
{
    RagePlayerState->ApplyPlayerStatsSnapshot(RestoredStats);
}
```

`TryConsumeExtraPlayerStats` reads and clears, for anything that must only be applied once.

```cpp
// In PossessedBy, so a later respawn doesn't teleport them back
FRagePlayerTransformSnapshot Restored;
if (URageHostMigrationSubsystem::TryConsumeExtraPlayerStats(this, RagePlayerState->GetUniqueId(), Restored))
{
    SetActorLocationAndRotation(Restored.Location, Restored.Rotation);
}
```

### Delegates

* `HostMigrationStartedDelegate` -> the old world is still alive, last chance to store.
* `HostMigrationSucceededDelegate` -> you've arrived.
* `HostMigrationFailedDelegate` -> the plugin doesn't send the player anywhere, that's your call.
