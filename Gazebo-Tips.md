## headlessモードで起動する

launchファイルを下記のように修正すればOKです。

視覚的に正しく動作しているかチェックしたい場合もあると思うので、launchファイルを複製することをお勧めします。

```diff
- <arg name="gui" value="true" />
+ <arg name="gui" value="false" />
- <arg name="headless" value="false" />
+ <arg name="headless" value="true" />
```

## heightmapのテクスチャを変更する

まず、`GAZEBAO_RESOURCE_PATH`環境変数の値を確認します。

```sh
$ echo $GAZEBAO_RESOURCE_PATH
/usr/share/gazebo-11:{その他のパス}
```

この場合だと、heightmapのテクスチャ画像は`/usr/share/gazebo-11/media/materials/textures`配下に格納されています。

worldファイルで好きなテクスチャ画像を指定すれば良いのですが、Gazeboを起動する前にキャッシュを削除しなければ反映されません。

```sh
$ rm -rf ~/.gazebo/paging
```