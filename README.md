# renovate/discussions/43353

## Current behavior

Renovate raises a PR whose `pom.xml` is **invalid XML**: a `<*.version>` tag
loses its closing `>`.

```diff
-  <version>0.9.0</version>
+  <version>0.10.0</version>
   <properties>
-    <commons-lang3.version>3.0</commons-lang3.version>
+    <commons-lang3.version3.20.0</commons-lang3.version>   ← dropped '>', does not parse
-    <jackson-core.version>2.9.0</jackson-core.version>
+    <jackson-core.version>2.22.0</jackson-core.version>
```

## Expected behavior

Valid XML:

```xml
  <version>0.10.0</version>
  <properties>
    <commons-lang3.version>3.20.0</commons-lang3.version>
    <jackson-core.version>2.22.0</jackson-core.version>
```

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/43353
