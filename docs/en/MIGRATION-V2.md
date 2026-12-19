# Importing data from awg-portal 2.x

[Русский](../MIGRATION-V2.md) · English

Portal v3 reads the awg-portal 2.x database and migrates interfaces and peers.
Accounts are not migrated: sign-in and roles come from the IdP. The v2 database is
not modified; the portal opens it read-only.

## What is migrated

| Entity | Migrated | Note |
| --- | --- | --- |
| users | no | accounts and roles live in the IdP; import does not create or change them |
| interfaces | yes | address, port, MTU, Linux name; unsupported values are dropped with a warning |
| peers | yes | name, address, allowed IPs, enabled state |
| row owners | no | `owner_user_id = NULL`: imported interfaces and peers are visible only to administrators |
| interface and peer keys | no | reissued |
| preshared keys | no | reissued |
| firewall rules | no | in v2 they lived in `PostUp`/`PostDown`; in v3 the firewall starts empty |
| sessions and statistics | no | v3 counters start from zero |

After the import, all clients need a new `.conf`: the key pair is different, and
the old file will not complete a handshake.

## Main scenario: import from the panel

1. Sign in as an administrator: the item is available only to the `admin` role.
2. Open the user menu (the avatar in the header) and choose **Import database**.
3. Choose a `.db` or `.sqlite` file or drag it into the window. The path field is
   not used: the browser sends the file itself.
4. Click **Check**. The portal uploads a copy, checks the SQLite magic bytes, and
   shows a preview: interfaces, peers, row actions, warnings, and errors.
5. If the preview returned warnings, check **Accept warnings**. Without it the
   import is blocked: every import carries at least the key reissue warning.
6. Click **Import**. The report shows the number of interfaces and peers created
   and the state of each interface.

The uploaded copy lives in the portal's temporary directory with mode `0600` and is
deleted after the check or import regardless of the outcome. The file name and
`Content-Type` are not used to decide the content. Uploading the same file again is
idempotent: rows migrated earlier get `skip`.

The size limit is `PORTAL_IMPORT_V2_MAX_BYTES`, 64 MiB by default. A file above the
limit gets 413 `import_v2.too_large`; a file that is not SQLite gets 422
`import_v2.source_invalid`.

## Headless: file on the server

Scenario for CLI and automation. Instead of uploading, the portal reads the copy
from an absolute path.

1. Snapshot the v2 database and put it on the portal server:

   ```bash
   sudo install -d -m 0750 /var/lib/portalawg3/import
   sudo chown root:portalawg3 /var/lib/portalawg3/import
   sudo cp awg-portal.db /var/lib/portalawg3/import/awg-portal-v2.db
   sudo chown root:portalawg3 /var/lib/portalawg3/import/awg-portal-v2.db
   sudo chmod 0640 /var/lib/portalawg3/import/awg-portal-v2.db
   ```

   A `0700` directory owned by `root` will not let the portal read the file: the
   response will be `503 import_v2.source_unavailable`. You need `0750` and the
   portal group.

2. Set the path in `portal.env`:

   ```text
   PORTAL_IMPORT_V2_PATH=/var/lib/portalawg3/import/awg-portal-v2.db
   ```

   The value must be absolute. The portal opens the file read-only and does not
   overwrite it.

3. Restart the portal.

4. Call `POST /import/v2/preview` and `POST /import/v2/run` with no request body.
   Without a body and without `PORTAL_IMPORT_V2_PATH`, both return 503
   `import_v2.source_unavailable`.

## Preview

`POST /import/v2/preview` with a file or without a body (see above). The request
writes nothing.

The response contains:

| Field | Meaning |
| --- | --- |
| `source` | path, size, sha256, and schema version of the file |
| `summary` | how many interfaces and peers were found and how many rows fall under each action |
| `interfaces`, `peers` | row-by-row plan: `create`, `skip`, `adopt`, `error` |
| `warnings` | what will be dropped or changed |
| `errors` | what makes the import impossible |
| `keysReissued` | always `true` |
| `notice` | text about key reissue |

Row actions:

- `create`: the object will be created;
- `skip`: the object already exists, a repeated run will not touch it;
- `adopt`: the existing object will be adopted: the local record matches the v2
  record;
- `error`: the row cannot be migrated.

Warnings:

| Code | Meaning |
| --- | --- |
| `import_v2.owners_not_transferred` | the database had owners, but accounts are not migrated: the rows will remain without an owner |
| `import_v2.interface_owner_missing` | the interface had an owner in v2; in v3 there is no owner |
| `import_v2.peer_owner_missing` | the peer had an owner in v2; in v3 there is no owner |
| `import_v2.interface_type_unsupported` | v2 interface type is not supported |
| `import_v2.listen_port_reassigned` | the port is taken, a free one was assigned |
| `import_v2.mtu_clamped` | MTU was clamped to an allowed value |
| `import_v2.dns_invalid` | some v2 DNS addresses were not parsed; valid ones were transferred to the interface |
| `import_v2.peer_expired` | the peer's expiry time has passed |
| `import_v2.peer_expiry_dropped` | expiry is not transferred |
| `import_v2.allowed_ips_replaced` | allowed IPs were recalculated |
| `import_v2.peer_duplicate` | duplicate peer |
| `import_v2.firewall_dropped` | `PostUp`/`PostDown` rules were not transferred |
| `import_v2.apply_failed` | the interface was created, but the daemon did not come up |

An owner in v2 is a warning, not an error: the import continues and the row
becomes visible to administrators. The full list of codes is in the release source
archive.

## Run

`POST /import/v2/run` with the same file and `acceptWarnings=true` (a form field or
JSON for the headless path) if the preview returned warnings. Without the flag,
the response is 422 `import_v2.warnings` with the list of warnings.

Rules:

- everything runs in one transaction: an error rolls back the entire import;
- a repeated run is idempotent: rows migrated earlier get `skip`;
- interfaces are applied after writing; a daemon failure does not roll back the
  import and appears in the report as the row `import_v2.apply_failed`;
- keys are generated anew for each interface, peer, and PSK;
- accounts are not created or changed.

Result: the same row plan, plus totals by action, the number of created rows, and
the state of interfaces.

## Old accounts

Versions before 0.18.0 imported v2 users (usually `role=admin, disabled=true`).
This import is no longer performed, but accounts already created remain in the
database and are not deleted automatically. After review, delete them manually.

An account linked to the IdP is deleted with the normal **Delete** action in the
**Users** section (directory write access is required). Local accounts created by
the old import have no link: the panel returns 409 `idp.identity_missing`. For
them, first take a database dump, then delete the row with an SQL query:

```sql
SELECT id, login, role, disabled FROM users WHERE login LIKE '%@%';
DELETE FROM users WHERE id = '<id>';
```

Deleting the local row does not revoke access in the IdP: if such a login exists
there, the next sign-in will create the account again. Delete it in the directory
first.

## Transferring `.conf` while preserving keys and routes

If you have textual v2 configurations instead of a database, the interface is transferred
with the pair `POST /interfaces/import/preview` and `POST /interfaces/import`. The
server `.conf` provides keys, port, MTU, and addresses; client `.conf` files
provide peer private keys, PSK, split-tunnel `AllowedIPs`, keepalive, and DNS for
reconciliation. Keys and PSK are not reissued.

From the client `.conf`, the following is taken:

| Key | What happens |
| --- | --- |
| `PrivateKey` | stored encrypted; the public key is derived from it and matches the file to a peer |
| `PresharedKey` | stored; a mismatch with the server file is an error |
| `[Peer] AllowedIPs` | stored as the client route list; split-tunnel does not become full-tunnel |
| `PersistentKeepalive` | stored in the peer if the value is 0–65535; otherwise `import.invalid_value`, the value is dropped |
| `[Interface] DNS` | compared with `metadata.dns`; mismatch is `import.dns_mismatch` |
| `Endpoint` | not stored: it is derived from the interface address; warning `import.endpoint_ignored` |

If `[Peer] AllowedIPs` is absent from the file, the portal keeps `0.0.0.0/0, ::/0`
and warns with `import.allowed_ips_defaulted`. There is no silent full-tunnel.

### Metadata manifest

`.conf` does not contain names, owners, expiry times, schedules, or interface DNS.
They are passed in the optional `metadata` field of the same request:

```json
{
  "config": "[Interface]\nPrivateKey = ...\n...",
  "clientConfigs": ["[Interface]\nPrivateKey = ...\n..."],
  "acceptWarnings": true,
  "metadata": {
    "dns": ["1.1.1.1", "8.8.8.8"],
    "peers": [
      {
        "publicKey": "base64",
        "name": "office-laptop-01",
        "ownerUserId": "8f14e45f-ea6c-4c1f-9f0a-3f5f7c4a1b2d",
        "expiresAt": "2026-12-31T21:00:00Z",
        "disabled": false,
        "workSchedule": [
          {"days": [1, 2, 3, 4, 5], "start": "08:00", "end": "18:00"}
        ],
        "notes": "перенесён из v2"
      }
    ]
  }
}
```

Rules:

- peers are matched only by `publicKey`; a key not found among the parsed files is
  an error `import.metadata_key_unknown`; a repeated key is an error
  `import.metadata_key_duplicate`;
- the manifest does not change `private_key`, `preshared_key`, `public_key`,
  addresses, or allowed IPs. It supplements `.conf` and never rewrites keys;
- `ownerUserId` is validated: if the account does not exist or is disabled, the
  warning `import.owner_unknown` is returned and the field is not applied. An
  operator can assign only themselves; otherwise the error is
  `import.metadata_owner_forbidden`;
- `expiresAt` is RFC 3339; an empty string or `null` leaves the peer without an
  expiry;
- `disabled: true` keeps the peer disabled: it exists in the database and panel
  but does not enter the running interface;
- `workSchedule` uses the same `PeerWorkScheduleWindow` format as `POST /peers`;
- `notes` is not stored: v3 peers have no such field. A non-empty value produces
  the warning `import.metadata_unsupported`;
- In v3 DNS is interface-level only. Per-peer DNS cannot be expressed, so one
  `metadata.dns` list goes into all client configurations of the interface.

### Preview and run

In the `preview` response, the `metadataPlan` field shows the decision for each
peer: `create` (the manifest changes something), `skip` (adds nothing), or `error`
(the entry blocks the import). `update` is reserved for a future run of the
manifest against an existing interface; the current import always creates a new
one.

Warnings block the run until `acceptWarnings: true` is passed. This also applies to
`import.endpoint_ignored`: every client `.conf` carries `Endpoint`, so a real
migration always runs with warning confirmation. The preview returns all of them,
including `import.dns_not_set` (DNS is present in the file but not in the
manifest) and `import.key_ignored` (other keys of `.conf`).

Re-running the same import does not create duplicates: the public keys are already
taken, and the response is 409 `peer.public_key_conflict`.

### Verification after transfer

| What | How |
| --- | --- |
| AllowedIPs | download the peer's `.conf` and compare `[Peer] AllowedIPs` with the v2 file |
| server file | `GET /interfaces/{id}/config`: the peer's `AllowedIPs` are its `/32` and `/128` addresses; the client split-tunnel does not appear there |
| keys | `PrivateKey`, `PresharedKey`, and the public key in the downloaded `.conf` match v2 |
| DNS | the `DNS` line in the client `.conf` equals `metadata.dns` |
| metadata | names, expiry times, `disabled`, owners, and schedule are visible in the panel |

## Limitations

- Transfer is only from v2 to v3. There is no reverse transfer.
- Firewall rules are not transferred: configure zones, policies, and NAT again.
- Statistics are not transferred: `traffic_lifetime` starts from zero.
- Row owners are not transferred: only an administrator sees imported interfaces
  and peers. A peer gets an owner in the panel through the "Assign owner" action;
  an interface has no owner in the panel.
- Importing a server `.conf` inside v3 is a separate operation; it is useful when
  you have textual configurations rather than a database. The `metadata` manifest
  transfers names, expiry times, owners, peer schedules, and interface DNS.

## Rollback

The import changes only the v3 database. To return to the state before the import:

1. Stop the portal and approver.
2. Restore the v3 dump taken before the import:

   ```bash
   sudo systemctl stop portalawg3-approver portalawg3
   sudo -u postgres pg_restore --clean --if-exists -d portalawg3 /var/backups/portal-<дата>.dump
   sudo systemctl start portalawg3 portalawg3-approver
   ```

3. Remove `PORTAL_IMPORT_V2_PATH` from `portal.env` if the import is no longer
   needed.

The v2 database was not changed, so the v2 application continues to work with it
as before. Clients that were already given new `.conf` files from v3 must return
to v2 configurations after the rollback.

## Post-import verification

| What | How |
| --- | --- |
| number of interfaces and peers | the "Interfaces" screen and the `GET /interfaces`, `GET /peers` API |
| interfaces came up | `ip link show`, the "Status" tab |
| row owners | imported rows have no owner; an administrator sees them |
| keys reissued | download `.conf` for several peers and check the handshake on the client |
| firewall empty | the "Firewall" screen: no rules until they are created |
| audit | the import event is visible in the journal with the actor and row count |
