# Mifjpn-PT — Standard Single-Layer Edition

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/mifjpn/mifjpn-pt/blob/main/LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20%20--%2026.x-brightgreen.svg)](https://www.minecraft.net/)
[![Iris + Sodium](https://img.shields.io/badge/Iris%20%2B%20Sodium-Required-orange.svg)](https://irisshaders.dev/)
[![LabPBR](https://img.shields.io/badge/Material-LabPBR%201.3-purple.svg)](https://shaderlabs.org/wiki/LabPBR_Material_Standard)

> **Edition Scope — Standard Single-Layer Edition (`Entry to Midrange GPU Tier`)**
> Baseline edition of the `Mifjpn-PT` shader family, engineered for lean GLSL register pressure and broad GPU scalability from default `HIGH` down to lightweight `POTATO` / `LOW` profiles.

## Mifjpn-PT Series Comparison

Each edition compiles a distinct GLSL program topology and texture-fetch budget matched to its target hardware tier:

| Edition | Target Tier & Design Goal | Cloud & Sky Architecture | Denoiser & Weather Pipeline |
| :--- | :--- | :--- | :--- |
| **`Mifjpn-PT`** *(This Pack)* | **Standard Single-Layer**<br>Entry to Midrange GPUs | 9 km planar 3D volumetric cloud slab (`192m`) + Chapman Rayleigh/Mie/ozone sky | Variance-guided temporal SSPT GI + 3D DDA raindrops & wet puddles |
| **[`Mifjpn-PT-Clouds`](https://github.com/mifjpn/mifjpn-pt-clouds)** | **Lightweight Dual-Layer Clouds**<br>Midrange GPUs | 22 km spherical cumulus (`320m`) + Cirrus/Cirrocumulus (`2400m`) + cobalt ozone sky | Lightweight temporal SSPT GI (zero extra spatial bilateral passes) |
| **[`Mifjpn-PT-Clouds-Refurbish`](https://github.com/mifjpn/mifjpn-pt-clouds-refurbish)** | **Multi-Stage HDR Denoise & 3D Storm**<br>High-Throughput GPUs | 32 km convective cumulus (`1024m`) + ±20-chunk 4-tap 3D cloud raycast shadows | 2-stage edge-preserving denoiser + 3D storm rain & protected snow pass |

---

## Key Rendering Features

- **Screen-Space Path-Traced GI & Variance-Guided Temporal Denoiser**: R2 quasirandom cosine-hemisphere ray marching with branchless orthonormal basis (ONB), 1st/2nd moment-clamped temporal accumulation (`deferred1`), and normal/depth-aware spatial upsampling (`deferred2`).
- **Direct Illumination, Reversed-Z Shadows & LabPBR 1.3**: Height-correlated Smith-GGX microfacet specular BRDF, conductor `F0` presets, 32-step tile-wrapped Parallax Occlusion Mapping (`POM`), automatic luma-gradient normals for vanilla textures, 10-step contact shadows, colored translucent/water shadows, and full **Minecraft 26.x Reversed-Z** shadow compatibility (including first/third-person player shadows).
- **Analytical Spherical Atmosphere & Dimension Volumes**: Chapman airmass Rayleigh/Mie/Chappuis-ozone scattering, biome-adaptive haze/ground mist/desert heat shimmer, single-layer 3D volumetric clouds with camera wake, Nether 3D soot/molten lava crust/rising embers, and End domain-warped nebula/solar eclipse/volumetric void mist sea.
- **28-Band Ocean & Rain Wetness Optics**: Jacobian-advected wave spectrum with ray-marched parallax, exact unpolarized dielectric Fresnel (`IOR 1.333`), Beer-Lambert spectral absorption, Hessian underwater caustics, 3D world-space DDA raindrops, porous surface darkening, basin puddles, ripples, and wall water rivulets.

## Requirements & Verified Compatibility

- **Required Core**: Minecraft Java Edition `1.20` – `26.x` + **Sodium** + **Iris Shaders** *(OptiFine and Canvas are not supported)*.
- **Verified Mod & Pack Compatibility**:
  - **Physics Mod**: Supports `PHYSICS_OCEAN_V3` wave/foam hooks and dynamic snow *(Note for MC 26.3: if terrain or entity shadows disappear, set `Options -> Physics Settings -> Smoke` to `Off`)*.
  - **RealisticSeasons**: Verified across seasonal biome changes, clear skies, rain, rain-thunderstorms, snowfall, and snow-thunderstorms.
  - **PBR Formats**: Supports **LabPBR 1.3** and **OldPBR (Legacy)** resource packs, as well as vanilla resource packs via automatic luma-gradient normals.

## Performance Profiles & Installation

Includes 6 built-in profiles (`POTATO`, `LOW`, `MEDIUM`, `HIGH`, `ULTRA`, `RTX_MAX`) localized in **English (`en_us`)** and **Japanese (`ja_jp`)**. Place `Mifjpn-PT.zip` directly into `.minecraft/shaderpacks/` *(do not unzip)* and select it in **Options → Video Settings → Shader Packs**.

## License

Distributed under the [MIT License](https://github.com/mifjpn/mifjpn-pt/blob/main/LICENSE).

---

# Mifjpn-PT — 単層標準版（日本語ドキュメント）

> **エディション位置付け：単層標準版（エントリー〜ミドル帯GPU向け標準パイプライン）**
> 追加の空間デノイズパスや多層雲レイマーチングを持たず、GLSLレジスタ圧とVRAM帯域消費を抑えたシリーズ標準版です。標準設定（`HIGH`）から `POTATO` プロファイルによる軽量動作まで6段階で調整できます。

## シリーズ3エディションの比較

| エディション | 設計目的・対象GPU帯 | 雲・大気散乱アーキテクチャ | デノイズ・天候パイプライン |
| :--- | :--- | :--- | :--- |
| **`Mifjpn-PT`** *(本パック)* | **単層標準版**<br>エントリー〜ミドル帯GPU | 9km平面3Dボリューム雲（高度`192m`）＋ チャップマン球面大気 | 時間軸分散クランプSSPT GI ＋ 3D空間DDA雨滴・水たまり |
| **[`Mifjpn-PT-Clouds`](https://github.com/mifjpn/mifjpn-pt-clouds)** | **軽量2層球殻雲版**<br>ミドル帯GPU | 22km球殻積雲（高度`320m`）＋ 高層巻雲・うろこ雲（`2400m`）＋ 低濁度オゾン青空 | 軽量時間軸SSPT GI（重負荷な空間バイラテラル処理を省略） |
| **[`Mifjpn-PT-Clouds-Refurbish`](https://github.com/mifjpn/mifjpn-pt-clouds-refurbish)** | **多段HDRデノイズ＋3D天候統合版**<br>広帯域GPU向け | 32km球殻対流雲（高度`1024m`）＋ ±20チャンク精密4タップ3D雲影 | 2段階エッジ保存デノイズ ＋ 3層DDA屈折雨カーテン＆雪結晶保護パス |

## 主な特徴・動作環境・検証済み連携Mod

外部バイナリテクスチャを含まないプロシージャルGLSL実装です。R2準乱数スクリーンスペース・パストレーシングGI、Smith-GGX直接光、28バンド海洋波浪・水中コースティクス、LabPBR 1.3 / 旧PBR形式（OldPBR）・POM・バニラ自動法線生成、ネザー／エンド専用ボリューム演出、および **Minecraft 26.x Reversed-Z シャドウ（一人称・三人称の自キャラ影含む）** に対応しています。

- **必須環境**: Minecraft Java Edition `1.20` – `26.x` ＋ **Sodium** ＋ **Iris Shaders**（OptiFine / Canvas 非対応）
- **実機確認済みMod・フォーマット**:
  - **Physics Mod**: 海洋物理（`Ocean v3`）の波浪変位・白波フック、積雪メッシュ対応（※MC 26.3環境で影が消える場合は `Physics Settings -> Smoke` を `Off` に設定してください）
  - **RealisticSeasons**: 四季バイオーム変化、晴天・雨・雨雷・雪・雪雷での正常動作を確認済み
  - **PBRフォーマット**: LabPBR 1.3 および 旧PBR形式（OldPBR）に対応

## 導入方法・ライセンス

`Mifjpn-PT.zip` を解凍せずに `.minecraft/shaderpacks/` に配置し、ゲーム内のシェーダーパック一覧から選択してください（日英2言語UI搭載）。本シェーダーは [MIT License](https://github.com/mifjpn/mifjpn-pt/blob/main/LICENSE) の下で公開されています。
