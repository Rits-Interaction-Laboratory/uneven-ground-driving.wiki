launchファイルを下記のように修正すればOKです。

```diff
- <arg name="gui" value="true" />
+ <arg name="gui" value="false" />
- <arg name="headless" value="false" />
+ <arg name="headless" value="true" />
```