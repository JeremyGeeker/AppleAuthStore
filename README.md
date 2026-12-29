# AppleAuthStore

Apple ID, iCloud, APNs, Activation, Keychain, App Store, and FairPlay compatibility stack for non-SEP iOS/iPadOS 27 (`arm64e`, stock AMFI/Sandbox/APFS, 16 KiB page safe).

## Layout

- `compat/AppleAuthStoreCompat.mm` — Process-isolated `DYLD_INTERPOSE` + Objective-C++ compatibility library (`/usr/lib/libunixnu_apple_auth_store.dylib`): Keychain `akpu -> cku` across auth/iCloud/APNs/store daemons, AuthKit/Anisette (`AKAnisetteProvisioningService`, `AKAnisetteProvisioningController`, `AKNativeAnisetteService`, `.icloud.com` + `.icloud.com.cn`), `cdpd`, `cloudd` (dual-persona + C2 + HTTP/3 opt-out), `apsd` standalone PKCS#12 identity, `mobileactivationd`, App Store / AMS / Mescal / FairPlay guards & 5-stage Variant B IPA rewrite, `installd` sync decrypt (HTTP `:6969` + Seatbelt-safe `.fpdec_req_*` fallback), `passd`, and opt-in `nehelper` VPN guard.
- `anisetted/` — `unixnu-anisetted` (`127.0.0.1:6969`): `apple-auth` v0.1.3 ADI/Store/MD/KBSYNC, in-process `fpdec` + `libunixnu-ldid.dylib` TeamID-preserving resign, `kqueue` watcher for `/private/var/containers/Bundle/Application/.fpdec_req_*` & credential-dir hot-arming (`.fpdec_armed`), `/v1/fairplay/{status,decrypt,scan,import}`.
- `sapd/` — Optional on-device NAC/Mescal signing daemon (`127.0.0.1:8099`, Unicorn strict W^X).
- `kernel-pager/` — Opt-in in-kernel `apple_protect_pager` FairPlay driver (`unixnu-fp-pager=1`, `/dev/unixnu_fp`, `kern.unixnu_fp_stats`) and `vm-apple-protect-decrypt-err.patch`.
- `patches/xnu/` — `apple-auth-store-inject.patch` (`ios-auth-compat=1` / `ios-store-compat=1`, `csblob_get_identity` AMFI call 90 `0xbfULL`, colon-append `DYLD_INSERT_LIBRARIES`) and `csops-entitlements-teamid.patch`.
- `scripts/` — Cross-build scripts (`build-compat.py`, `build-anisetted.py`, default `--pagesize 16384`), APNs P12 minter, NAC loopback relay, and FairPlay credential helpers.
- `tests/` — Host ASan+UBSan unit tests (`test_anisetted_http.c`, `test_absinthe_nac.c`, `test_fairplay_pager.c`, `test_fpdec_crypto.c`, `test_compat_policy.c`, `test_fp_dead_xpc.m`).

## Build & Test

```sh
# Host unit tests (ASan + UBSan)
clang -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined tests/test_anisetted_http.c -o /tmp/t1 && /tmp/t1
clang -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined tests/test_absinthe_nac.c sapd/absinthe_nac.c -o /tmp/t2 && /tmp/t2
clang -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined tests/test_fairplay_pager.c -o /tmp/t3 && /tmp/t3
clang -std=c11 -Wall -Wextra -Werror -Wno-unused-function -fsanitize=address,undefined -DUNIXNU_FPDEC_LIBRARY_ONLY tests/test_fpdec_crypto.c anisetted/fpdec.c -o /tmp/t4 && /tmp/t4
clang -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined tests/test_compat_policy.c -o /tmp/t5 && /tmp/t5
clang -fobjc-arc -Wall -Wextra -Werror -fsanitize=address,undefined -framework Foundation tests/test_fp_dead_xpc.m -o /tmp/t6 && /tmp/t6

# Cross-compile for iOS 27 (arm64e, 16 KiB codesign pagesize)
python3 scripts/build-compat.py --output build/compat --pagesize 16384
python3 scripts/build-anisetted.py --output build/unixnu-anisetted --pagesize 16384 --sign
```

## Store GUID alignment (non-SEP App Store purchases)

On non-SEP devices the post-authentication `MZBuy` retry could return HTTP 500
(`AMSErrorDomain 301`) because `+[AMSDevice deviceGUID]` /
`-[SSDevice uniqueDeviceIdentifier]` returned a 40-hex value while kbsync/FairPlay used the
persistent 12-hex `store_guid`. `compat` now reads `store_guid` and `store_align` from
`unixnu-anisetted`'s loopback `/health` and returns that 12-hex GUID from:

- `+[AMSDevice deviceGUID]`
- `+[AMSDevice uniqueDeviceId]`
- `-[SSDevice uniqueDeviceIdentifier]`

`unixnu-anisetted` reads an optional `/private/var/db/unixnu-auth/store_align.txt`:

| value | behavior |
|---|---|
| missing / `guid` (default) | GUID alignment only; keeps the native iOS UA and FairPlay `dt`. Recommended. |
| `guid,dt` | additionally reports FairPlay device type `dt:1` (experimental). |
| `guid,dt,ua` | additionally uses the MacAppStore `(dt:1)` UA on `/auth/v1/native/fast` and `buyProduct` (experimental: yields plaintext IPAs for Mac-compatible apps, but iOS-only apps can receive `MZCommerce.OsIncompatible`). |
| `none` | disable all alignment. |
| `noacd`, `noacd_guid`, `noacd_dt`, `noacd_ua` | per-`accountsd` opt-outs (comma-separated with the tokens above). |

The mode is cached per process; restart the store/auth daemons or reboot after editing.
`/health` is loopback-only. Request diagnostics log header-name presence bitmasks only,
never header values or credentials.

Acknowledgements: based on [nx789j-hakios-ios26](https://github.com/GIT-LINCC/nx789j-hakios-ios26) (MPL-2.0; see [LICENSE](LICENSE)).
