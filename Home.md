# Branch Information
Please refer to the following information about the purpose is for each branch of this repository.

**Software Update Policy:**
* When a new BSP is released, support is changed to that new branch. At that time, the old BSP branch is no longer updated. Any bug fixes or improvements are only pushed to the latest active branch.
* There might be more than one active branch because no all SoC device are on the same branch.
* Please make effort to switch to the latest branch to avoid known issue. By using 'git rebase', you should be able to easily migrate your local comit changes to the latest branch.

**Status Values:**
* **Active**: This branch is supported and might receive updates between releases.
* **EOL**: No future updates to this branch.
* **Preparing**: This branch is still in development and not tested yet.

# Linux-6.12 kernel

[all 6.12 branches](https://github.com/renesas-rz/rz_linux-cip/branches/all?query=6.12-)

| Branch | Status | MPU | Description |
| --- | --- | ---| --- |
| [rz-6.12-cip7](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.12-cip7) |Preparing| RZ/G2L | BSP-Plus v3.0<br>linux-6.12.43 |
| [rz-6.12-cip3](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.12-cip3) |Active| RZ/G2L | BSP-Plus v2.0<br>linux-6.12.34 |
| [rz-6.12-cip1](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.12-cip1) |EOL| RZ/G2L | BSP-Plus v1.0<br>linux-6.12.29 |



# Linux-6.1 kernel

[all 6.1 branches](https://github.com/renesas-rz/rz_linux-cip/branches/all?query=6.1-)

| Branch | Status | MPU | Description |
| --- | --- | ---| --- |
| [rz-6.1-cip43](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.1-cip43) |Active| RZ/G3E <br> RZ/G2L<br>RZ/V2H<br>RZ/V2N | VLP v4.0.x<br>linux-6.1.141 |
| [rz-6.1-cip43-rt23](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.1-cip43-rt23) |Active| RZ/G3E <br>RZ/G2L<br>RZ/V2H<br>RZ/V2N | VLP v4.0.x<br>linux-6.1.141 |
| [rz-6.1-cip28](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.1-cip28) |Active| RZ/G3E <br> RZ/G2L | VLP v4.0.x<br>linux-6.1.107 |
| [rz-6.1-cip28-rt15](https://github.com/renesas-rz/rz_linux-cip/tree/rz-6.1-cip28-rt15) |Active| RZ/G3E <br> RZ/G2L | VLP v4.0.x<br>linux-6.1.107 |
| [rzv2n-6.1-cip28](https://github.com/renesas-rz/rz_linux-cip/tree/rzv2n-6.1-cip28) | Active | RZ/V2N | AI SDK v5.10 <br>linux-6.1.107 |
| [v2n/rz-6.1-cip28](https://github.com/renesas-rz/rz_linux-cip/tree/v2n/rz-6.1-cip28) | EOL | RZ/V2N | Temporary <br>linux-6.1.107 |

# Linux-5.10 kernel

[all 5.10 branches](https://github.com/renesas-rz/rz_linux-cip/branches/all?query=5.10-)

| Branch | Status | MPU | Description |
| --- | --- | ---| --- |
| [rz-5.10-cip54](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip54) |Active| RZ/G3x : S<br> RZ/G2x : H, N, M, E, L, LC, UL <br> RZ/G1x : H, N, M, E <br> RZ/V2x : L<br> RZ/Five | VLP v3.0.7<br>linux-5.10.229 |
| [rzv2h-5.10-cip17](https://github.com/renesas-rz/rz_linux-cip/tree/rzv2h-5.10-cip17) |Active| RZ/V2H | RZ/V2H AI SDK v4.00<br>linux-5.10.145 |
| [rzt2h-5.10-cip17](https://github.com/renesas-rz/rz_linux-cip/tree/rzt2h-5.10-cip17) |Active| RZ/T2H | RZ/T2H BSP<br>linux-5.10.145 |
| [rzt2h-5.10-cip17-rt7](https://github.com/renesas-rz/rz_linux-cip/tree/rzt2h-5.10-cip17-rt7) |Active| RZ/T2H | RZ/T2H BSP<br>linux-5.10.145 |
| [rz-5.10-cip41](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip41) |EOL| RZ/G3x : S<br> RZ/G2x: H, N, M, E, L, LC, UL <br> RZ/V2x: L<br> RZ/Five | VLP v3.0.6<br>linux-5.10.201 |
| [rz-5.10-cip41-rt17](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip41-rt17) |EOL| RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.6<br>linux-5.10.201 |
| [rzg3s-cip17](https://github.com/renesas-rz/rz_linux-cip/tree/rzg3s-cip17) |EOL| RZ/G3S | BSP v1.0.0<br>linux-5.10.145 |
| [rzg3s-cip17-rt7](https://github.com/renesas-rz/rz_linux-cip/tree/rzg3s-cip17-rt7) |EOL| RZ/G3S | BSP v1.0.0<br>linux-5.10.145 |
| [rz-5.10-cip36](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip36) |EOL| RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.5<br>linux-5.10.184 |
| [rz-5.10-cip36-rt14](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip36-rt14) |EOL| RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.5<br>linux-5.10.184 |
| [rz-5.10-cip29](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip29) |EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.4<br>linux-5.10.175 |
| [rz-5.10-cip29-rt12](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip29-rt12) |EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.4<br>linux-5.10.175 |
| [v2ma/rz-5.10-cip29](https://github.com/renesas-rz/rz_linux-cip/tree/v2ma/rz-5.10-cip29) |Preparing| RZ/V2MA | <br>linux-5.10.175 |
| [v2m/rz-5.10-cip29](https://github.com/renesas-rz/rz_linux-cip/tree/v2m/rz-5.10-cip29) |Preparing| RZ/V2M | <br>linux-5.10.175 |
| [rz-5.10-cip22](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip22) | EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.3<br>linux-5.10.158 |
| [rz-5.10-cip22-rt9](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip22-rt9) | EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.3 <br>linux-5.10.175
| [rz-5.10-cip17](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip17) | EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> RZ/Five | VLP v3.0.2<br>linux-5.10.145 |
| [rz-5.10-cip13](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip13) | EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L | VLP v3.0.1<br>linux-5.10.131 |
| [rz-5.10-cip13-rt5](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip13-rt5) | EOL | RZ/G2H,N,M,E,L,LC,UL <br> RZ/V2L<br> | VLP v3.0.1<br>linux-5.10.131 |
| [rz-5.10-cip3](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip3) | EOL | RZ/G2H,N,M,E,L,LC,UL <br>RZ/V2L | VLP v3.0.0-update1<br>linux-5.10.104 |
| [rz-5.10-cip3-rt3](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip3-rt) | EOL | RZ/G2H,N,M,E,L,LC,UL <br>RZ/V2L | VLP v3.0.0-update1<br>linux-5.10.104 |
| [rz-5.10-cip1](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip1) | EOL | RZ/G2H,N,M,E,L,LC,UL <br>RZ/V2L | VLP v3.0.0<br>linux-5.10.83 |
| [rz-5.10-cip1-rt1](https://github.com/renesas-rz/rz_linux-cip/tree/rz-5.10-cip1-rt1) | EOL | RZ/G2H,N,M,E,L,LC,UL <br>RZ/V2L| VLP v3.0.0<br>linux-5.10.83 |
| |
| [rzfive-5.10-cip1](https://github.com/renesas-rz/rz_linux-cip/tree/rzfive-5.10-cip1) | EOL | RZ/Five | |
| develop/rzfive-v5.10-exp | EOL | RZ/Five | |

# Linux-4.19 kernel
| Branch | Status | MPU | Description |
| --- | --- | ---| --- |
| rzg2-cip103 | active | RZ/G2H,N,M,E | VLP64 v1.0.18 |
| rzg2-cip103-rt33 | active | RZ/G2H,N,M,E | VLP64 v1.0.18-RT |
| rzg2-cip101 | active | RZ/G2H,N,M,E | VLP64 v1.0.17 |
| rzg2-cip101-rt32 | active | RZ/G2H,N,M,E | VLP64 v1.0.17-RT |
| rzg2-cip94 | active | RZ/G2H,N,M,E | VLP64 v1.0.16 |
| rzg2-cip94-rt29 | active | RZ/G2H,N,M,E | VLP64 v1.0.16-RT |
| rzg2-cip85 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.15 |
| rzg2-cip85-rt27 | active | RZ/G2H,N,M,E | VLP64 v1.0.15-RT |
| rzg2-cip78 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.14 |
| rzg2-cip78-rt26 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.14-RT |
| rzg2-cip74 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.13 |
| rzg2-cip74-rt25 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.13-RT |
| rzg2-cip69 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.12 |
| rzg2-cip69-rt24 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.12-RT |
| rzg2-cip62 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.11 |
| rzg2-cip62-rt23 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.11-RT |
| rzg2-cip54 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.10 |
| rzg2-cip54-rt21 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.10-RT |
| rzg2-cip45 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.9 |
| rzg2-cip45-rt19 | EOL | RZ/G2H,N,M,E | VLP64 v1.0.9-RT |
| |
| rzg2l-cip54 | EOL | RZ/G2L | BSP v1.4 |
| rzg2l-cip41 | EOL | RZ/G2L | BSP v1.3 |
| rzg2l-cip33 | EOL | RZ/G2L | BSP v1.1 |
| |
| rzv2l-cip41 | EOL | RZ/V2L | BSP v1.0 |
| rzv2l-cip33 | EOL | RZ/V2L | BSP v1.0 |

# Ignore
Please ignore these branches
* trial/rzg-5.10
* linux-4.19.y-cip
* rz-cip41-rt



