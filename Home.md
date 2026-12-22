## Versions
These are the currently maintained versions of the library

| Tag (geyser-grpc-connector)             | Yellowstone | Solana  | Branch                            |
|-----------------------------------------|-------------|---------|-----------------------------------|
| v0.20.1+yellowstone.14.0.0+solana.3.0   | 14.0.0      | 3.0.    | release/v0.20.x+yellowstone.14.0.0|
| v0.13.1+yellowstone.10.0.0+solana.3.0.6 | 10.0.0      | 3.0.6   | release/v0.13.x+yellowstone.10.0.0|
| v0.13.1+yellowstone.6.0.0+solana.2.2    | 6.0.0       | 2.2.12  | release/v0.13.x+yellowstone.6.0.0 |
| v0.13.1+yellowstone.5.0.0+solana.2.1    | 5.0.0       | 2.1.11  | release/v0.13.x+yellowstone.5.0.0 |
| v0.13.1+yellowstone.3.0.0+solana.2.0    | 3.0.0       | 2.0.16  | release/v0.13.x+yellowstone.3.0.0 |
| v0.13.1+yellowstone.2.0.0+solana.2.0    | 2.0.0       | 2.0.16  | release/v0.13.x+yellowstone.2.0.0 |

Version number scheme: v<connector_version>+yellowstone.<yellowstone_proto_version>+solana.<solana_version>
* connector_version: use semver
* yellowstone_proto_version: use crate version
* solana_version: branches should target major.minor where tags should target major.minor.patch

Cargo version number is <connector_version>+yellowstone.<yellowstone_proto_version>-solana.<solana_version> (e.g. "0.12.1+yellowstone.5.0.0-solana.2.1")

* latest development is on _main_ branch (solana 2.1 ATM)


