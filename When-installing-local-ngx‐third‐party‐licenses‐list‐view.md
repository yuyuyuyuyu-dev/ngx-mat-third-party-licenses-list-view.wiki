angular.json
```diff
{
  ...
  "projects": {
    "example-project": {
      ...
      "architect": {
        "build": {
          ...
          "options": {
+           "preserveSymlinks": true,
            ...
          }
        }
      }
    }
  }
}
```