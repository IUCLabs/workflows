<!-- kustomize-diff:0123456789abcdef run:42 -->
### kustomize diff: `apps`

5 changed, 2 failed to render, 1 unchanged.

| Root | Status | Resources |
|---|---|---|
| `apps/added` | root added | 1 added, 0 changed, 0 removed |
| `apps/base-fail` | **base render failed**; head shown as all added | 1 added, 0 changed, 0 removed |
| `apps/changed` | changed | 2 added, 1 changed, 1 removed |
| `apps/fence` | changed | 0 added, 1 changed, 0 removed |
| `apps/head-fail` | **head render failed** | |
| `apps/removed` | root removed | 0 added, 0 changed, 1 removed |
| `apps/secret` | changed | 0 added, 1 changed, 0 removed |

<details><summary>apps/added</summary>

```diff
--- a/apps/added/core_Namespace__added.yaml
+++ b/apps/added/core_Namespace__added.yaml
@@ -0,0 +1,4 @@
+apiVersion: v1
+kind: Namespace
+metadata:
+  name: added
```
</details>

<details><summary>apps/base-fail: base render error</summary>

```text
Error: accumulating resources: accumulation err='accumulating resources from 'missing.yaml': evalsymlink failure on 'apps/base-fail/missing.yaml' : lstat apps/base-fail/missing.yaml: no such file or directory': must build at directory: not a valid directory: evalsymlink failure on 'apps/base-fail/missing.yaml' : lstat apps/base-fail/missing.yaml: no such file or directory
```
</details>

<details><summary>apps/base-fail</summary>

```diff
--- a/apps/base-fail/core_ConfigMap__base-fail.yaml
+++ b/apps/base-fail/core_ConfigMap__base-fail.yaml
@@ -0,0 +1,6 @@
+apiVersion: v1
+data:
+  a: b
+kind: ConfigMap
+metadata:
+  name: base-fail
```
</details>

<details><summary>apps/changed</summary>

```diff
--- a/apps/changed/apps_Deployment_demo_web.yaml
+++ b/apps/changed/apps_Deployment_demo_web.yaml
@@ -4,7 +4,7 @@
   name: web
   namespace: demo
 spec:
-  replicas: 1
+  replicas: 2
   selector:
     matchLabels:
       app: web
@@ -14,5 +14,5 @@
         app: web
     spec:
       containers:
-        - image: nginx:1.27
+        - image: nginx:1.28
           name: web
--- a/apps/changed/core_ConfigMap_demo_old.yaml
+++ b/apps/changed/core_ConfigMap_demo_old.yaml
@@ -1,7 +0,0 @@
-apiVersion: v1
-data:
-  gone: "true"
-kind: ConfigMap
-metadata:
-  name: old
-  namespace: demo
--- a/apps/changed/core_Service_demo_web.yaml
+++ b/apps/changed/core_Service_demo_web.yaml
@@ -0,0 +1,10 @@
+apiVersion: v1
+kind: Service
+metadata:
+  name: web
+  namespace: demo
+spec:
+  ports:
+    - port: 80
+  selector:
+    app: web
--- a/apps/changed/rbac.authorization.k8s.io_ClusterRole__web-reader.yaml
+++ b/apps/changed/rbac.authorization.k8s.io_ClusterRole__web-reader.yaml
@@ -0,0 +1,11 @@
+apiVersion: rbac.authorization.k8s.io/v1
+kind: ClusterRole
+metadata:
+  name: web-reader
+rules:
+  - apiGroups:
+      - ""
+    resources:
+      - pods
+    verbs:
+      - get
```
</details>

<details><summary>apps/fence</summary>

``````diff
--- a/apps/fence/core_ConfigMap__readme.yaml
+++ b/apps/fence/core_ConfigMap__readme.yaml
@@ -1,9 +1,9 @@
 apiVersion: v1
 data:
   README.md: |
-    ```
-    old
-    ```
+    `````
+    new ```` breaks naive fences
+    `````
 kind: ConfigMap
 metadata:
   name: readme
``````
</details>

<details><summary>apps/head-fail: head render error</summary>

```text
Error: accumulating resources: accumulation err='accumulating resources from 'missing.yaml': evalsymlink failure on 'apps/head-fail/missing.yaml' : lstat apps/head-fail/missing.yaml: no such file or directory': must build at directory: not a valid directory: evalsymlink failure on 'apps/head-fail/missing.yaml' : lstat apps/head-fail/missing.yaml: no such file or directory
```
</details>

<details><summary>apps/removed</summary>

```diff
--- a/apps/removed/core_Namespace__removed.yaml
+++ b/apps/removed/core_Namespace__removed.yaml
@@ -1,4 +0,0 @@
-apiVersion: v1
-kind: Namespace
-metadata:
-  name: removed
```
</details>

<details><summary>apps/secret</summary>

```diff
--- a/apps/secret/core_Secret_demo_creds.yaml
+++ b/apps/secret/core_Secret_demo_creds.yaml
@@ -1,10 +1,10 @@
 apiVersion: v1
 data:
-  password: sha256:089512864531
+  password: sha256:09dcd37c7205
   unchanged: sha256:294095115732
 kind: Secret
 metadata:
   name: creds
   namespace: demo
 stringData:
-  token: sha256:0004041e5408
+  token: sha256:d59aeb4dcd3b
```
</details>

<sub>run [42](https://github.com/o/r/actions/runs/42) · commit 0123456</sub>
