## Versions
These are the currently maintained versions of the library

| Tag (geyser-grpc-connector)             | Yellowstone | Solana  | Branch                           |
|-----------------------------------------|-------------|---------|----------------------------------|
| v0.12.1+yellowstone.5.0.0+solana.2.1.   | 5.0.0       | 2.1.11  | release/v0.12.x+yellowstone.5.0.0|
| v0.12.1+yellowstone.3.0.0+solana.2.0    | 3.0.0       | 2.0.16  | release/v0.12.x+yellowstone.3.0.0|
| v0.12.0+yellowstone.2.0.0+solana.2.0    | 2.0.0       | 2.0.16  | release/v0.12.x+yellowstone.2.0.0|
| v0.11.0+yellowstone.2.0.0+solana.2.0    | 2.0.0       | 2.0.16  | release/v0.11.x+yellowstone.2.0.0|
| v0.10.6+yellowstone.1.15+solana.1.18    | 1.15        | 1.18.15 | release/v0.10.x+yellowstone.1.15 |
| v0.10.6+yellowstone.1.13+solana.1.18.9  | 1.13        | 1.18.9  | release/v0.10.x+yellowstone.1.13 |
| v0.10.3+yellowstone.1.12+solana.1.17.15 | 1.12        | 1.17.15 | release/v0.10.x+yellowstone.1.12 |

Version number scheme: v<connector_version>+yellowstone.<yellowstone_proto_version>+solana.<solana_version>
* connector_version: use semver
* yellowstone_proto_version: use crate version
* solana_version: branches should target major.minor where tags should target major.minor.patch

Cargo version number is <connector_version>+yellowstone.<yellowstone_proto_version>-solana.<solana_version> (e.g. "0.12.1+yellowstone.5.0.0-solana.2.1")

* latest development is on _main_ branch (solana 2.1 ATM)


