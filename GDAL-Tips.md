## 概要

> GDAL は、OSGeo財団がX/MITライセンスにより提供している、ラスターおよびベクター地理空間情報データフォーマットのための変換用ライブラリである。ライブラリとして、 サポートしている全てのフォーマットのためのラスターおよびベクター単一抽象データモデルを、呼び出し側アプリケーションに対し提供している。

本プロジェクトでは、DEMファイルのサイズ変換時に使用します。

## インストール方法

```sh
# Ubuntu
$ sudo apt install gdal-bin

# MacOS
$ brew install gdal

# Docker
$ docker pull osgeo/gdal:alpine-small-latest
```

---

### 地形マップのリサイズ

Gazeboの制約により、heightmapはの幅、高さはそれぞれ2n+1を満たす必要があるらしい。

単純に考えてwidth、heightを大きくするとスループットが低下しそうなので、129 * 129程度で良いかと。

```sh
gdalwarp -ts {width} {height} {変換前のTIFファイル} {変換後のTIFファイル}
```

### 地形マップの詳細表示

```sh
gdalinfo {TIFファイル}
```