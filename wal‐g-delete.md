Here is how `wal-g` handles this, `wal-g` does not automatically delete old backup chains when it creates a new full backup.

`wal-g` operates on a principle of explicit commands for safety. It will not delete any backup data unless you specifically tell it to. This prevents accidental data loss.

### Part 1: What Happens When a New Full Backup is Created?

When `wal-g` creates a new full backup (either because you ran `backup-push` without `--delta`, or because `WALG_DELTA_MAX_STEPS` was reached), the old chain becomes "obsolete" for future restores, but it is **not** immediately deleted.

Let's visualize the state of your backup repository:

**After Day 7 (New Full Backup "F2" is created):**

```
Backup Storage:
- Chain 1 (Now obsolete, but still exists):
  - Full Backup F1  (Day 1)
  - Delta 1         (Day 2)
  - Delta 2         (Day 3)
  - Delta 3         (Day 4)
  - Delta 4         (Day 5)
  - Delta 5         (Day 6)
- Chain 2 (The new, active chain):
  - Full Backup F2  (Day 7)
- All WAL files from Day 1 to Day 7
```

**After Day 8 (A new delta "D2-1" is created):**

```
Backup Storage:
- Chain 1 (Obsolete)
- Chain 2 (Active):
  - Full Backup F2  (Day 7)
  - Delta D2-1      (Day 8)
- All WAL files from Day 1 to Day 8
```

To restore to the latest state, `wal-g` only needs `Full Backup F2`, `Delta D2-1`, and the relevant WAL files. The entire `Chain 1` is no longer necessary for *future* restores.

### Part 2: How to Safely Delete Old Files (`wal-g delete`)

You must use the `wal-g delete` command to manage your backup retention. This command is powerful and has built-in safety mechanisms to prevent you from deleting backups that are still needed.

The most common ways to use `wal-g delete` are with `retain` or `before`.

#### **1. `delete retain` (Recommended Method)**

This tells `wal-g` to keep a specific number of **full backup chains** and delete everything older.

**Command Example:**
Imagine you want to keep the last 2 full backups and all their associated deltas and WAL files.
```bash
# Keep the 2 most recent full backup chains and delete everything else.
# The --confirm flag is required for the command to execute.
docker exec my-postgres-backup-sidecar wal-g delete retain 2 --confirm
```

**How it works:**
*   `wal-g` identifies all full backups.
*   It finds the 2 most recent ones (`F2` and `F1` in our example).
*   It marks `F2` and its delta chain (`D2-1`, etc.) as "to be kept."
*   It marks `F1` and its delta chain (`Delta 1` through `Delta 5`) as "to be kept."
*   It then identifies all backups and WAL files that are *older than the oldest retained full backup* (`F1`).
*   It securely deletes those older files. `wal-g` is smart enough to know it cannot delete a WAL file from Day 4 if it's needed for a restore within the `F1` chain.

#### **2. `delete before`**

This tells `wal-g` to find the last backup created *before* a specific timestamp or backup name and delete everything older.

**Command Example:**
```bash
# Delete everything before a specific full backup named 'base_000000010000000000000007'
docker exec my-postgres-backup-sidecar wal-g delete before base_000000010000000000000007 --confirm

# Delete everything older than 30 days
docker exec my-postgres-backup-sidecar wal-g delete before '30 days ago' --confirm
```

### Best Practice for Automation

The best way to prevent your backup storage from filling up is to integrate the `delete` command into your backup script.

A typical daily backup script scheduled with `cron` on the host machine would look like this:

**`daily_backup.sh`**

```sh
#!/bin/bash

# Define the container name for clarity
SIDECAR="my-postgres-backup-sidecar"
RETENTION_COUNT=7 # Keep the last 7 full backup chains

echo "Starting daily PostgreSQL backup..."

# Step 1: Push the next backup (will be delta or full based on WALG_DELTA_MAX_STEPS)
docker exec $SIDECAR wal-g backup-push

# Check if the backup was successful
if [ $? -ne 0 ]; then
  echo "Backup push failed! Aborting cleanup."
  exit 1
fi

echo "Backup push successful."
echo "Cleaning up old backups, retaining the last $RETENTION_COUNT full chains..."

# Step 2: Clean up old backups
docker exec $SIDECAR wal-g delete retain $RETENTION_COUNT --confirm

if [ $? -eq 0 ]; then
  echo "Cleanup successful."
else
  echo "Cleanup failed."
fi

echo "Backup process finished."
```

By running this script daily, you ensure a continuous cycle of backing up new data and purging old, unnecessary data, keeping your storage usage stable and predictable.