<!-- kustomize-diff:0123456789abcdef run:42 -->
### kustomize diff: `apps`

10 changed, 2 failed on one side, 1 failed on both sides, 2 unchanged.

| Root | Status | Resources |
|---|---|---|
| `apps/added` | root added | 1 added, 0 changed, 0 removed |
| `apps/base-fail` | **base render failed**; head shown as all added | 1 added, 0 changed, 0 removed |
| `apps/both-fail` | **render failed** (base and head) | |
| `apps/capital` | changed | 0 added, 1 changed, 0 removed |
| `apps/changed` | changed | 2 added, 1 changed, 1 removed |
| `apps/collide` | changed | 0 added, 2 changed, 0 removed |
| `apps/fence` | changed | 0 added, 1 changed, 0 removed |
| `apps/head-fail` | **head render failed** | |
| `apps/helm` | changed | 0 added, 1 changed, 0 removed |
| `apps/removed` | root removed | 0 added, 0 changed, 1 removed |
| `apps/secret` | changed | 0 added, 1 changed, 0 removed |
| `apps/secret-str` | changed | 0 added, 1 changed, 0 removed |
| `apps/yml` | changed | 0 added, 1 changed, 0 removed |

<details><summary>apps/added</summary>

```diff
--- a/apps/added/core_v1_Namespace__added.yaml
+++ b/apps/added/core_v1_Namespace__added.yaml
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
--- a/apps/base-fail/core_v1_ConfigMap__base-fail.yaml
+++ b/apps/base-fail/core_v1_ConfigMap__base-fail.yaml
@@ -0,0 +1,6 @@
+apiVersion: v1
+data:
+  a: b
+kind: ConfigMap
+metadata:
+  name: base-fail
```
</details>

<details><summary>apps/both-fail: head render error</summary>

```text
Error: accumulating resources: accumulation err='accumulating resources from 'missing.yaml': evalsymlink failure on 'apps/both-fail/missing.yaml' : lstat apps/both-fail/missing.yaml: no such file or directory': must build at directory: not a valid directory: evalsymlink failure on 'apps/both-fail/missing.yaml' : lstat apps/both-fail/missing.yaml: no such file or directory
```
</details>

<details><summary>apps/capital</summary>

```diff
--- a/apps/capital/core_v1_ConfigMap__capital.yaml
+++ b/apps/capital/core_v1_ConfigMap__capital.yaml
@@ -1,6 +1,6 @@
 apiVersion: v1
 data:
-  value: "1"
+  value: "2"
 kind: ConfigMap
 metadata:
   name: capital
```
</details>

<details><summary>apps/changed</summary>

```diff
--- a/apps/changed/apps_v1_Deployment_demo_web.yaml
+++ b/apps/changed/apps_v1_Deployment_demo_web.yaml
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
--- a/apps/changed/core_v1_ConfigMap_demo_old.yaml
+++ b/apps/changed/core_v1_ConfigMap_demo_old.yaml
@@ -1,7 +0,0 @@
-apiVersion: v1
-data:
-  gone: "true"
-kind: ConfigMap
-metadata:
-  name: old
-  namespace: demo
--- a/apps/changed/core_v1_Service_demo_web.yaml
+++ b/apps/changed/core_v1_Service_demo_web.yaml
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
--- a/apps/changed/rbac.authorization.k8s.io_v1_ClusterRole__web-reader.yaml
+++ b/apps/changed/rbac.authorization.k8s.io_v1_ClusterRole__web-reader.yaml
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

<details><summary>apps/collide</summary>

```diff
--- a/apps/collide/autoscaling_v1_HorizontalPodAutoscaler__web.yaml
+++ b/apps/collide/autoscaling_v1_HorizontalPodAutoscaler__web.yaml
@@ -3,7 +3,7 @@
 metadata:
   name: web
 spec:
-  maxReplicas: 3
+  maxReplicas: 5
   scaleTargetRef:
     apiVersion: apps/v1
     kind: Deployment
--- a/apps/collide/rbac.authorization.k8s.io_v1_ClusterRole__system%3Afoo%3Abar.yaml
+++ b/apps/collide/rbac.authorization.k8s.io_v1_ClusterRole__system%3Afoo%3Abar.yaml
@@ -6,6 +6,6 @@
   - apiGroups:
       - ""
     resources:
-      - pods
+      - secrets
     verbs:
       - get
```
</details>

<details><summary>apps/fence</summary>

``````diff
--- a/apps/fence/core_v1_ConfigMap__readme.yaml
+++ b/apps/fence/core_v1_ConfigMap__readme.yaml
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

<details><summary>apps/helm</summary>

```diff
--- a/apps/helm/core_v1_ConfigMap_demo_demo-greeting.yaml
+++ b/apps/helm/core_v1_ConfigMap_demo_demo-greeting.yaml
@@ -1,6 +1,6 @@
 apiVersion: v1
 data:
-  greeting: hello
+  greeting: hi
 kind: ConfigMap
 metadata:
   name: demo-greeting
```
</details>

<details><summary>apps/removed</summary>

```diff
--- a/apps/removed/core_v1_Namespace__removed.yaml
+++ b/apps/removed/core_v1_Namespace__removed.yaml
@@ -1,4 +0,0 @@
-apiVersion: v1
-kind: Namespace
-metadata:
-  name: removed
```
</details>

<details><summary>apps/secret</summary>

```diff
--- a/apps/secret/core_v1_Secret_demo_creds.yaml
+++ b/apps/secret/core_v1_Secret_demo_creds.yaml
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

<details><summary>apps/secret-str</summary>

```diff
--- a/apps/secret-str/core_v1_Secret__opaque-string.yaml
+++ b/apps/secret-str/core_v1_Secret__opaque-string.yaml
@@ -1,5 +1,5 @@
 apiVersion: v1
-data: 'masked, not a map: sha256:128879eef662'
+data: 'masked, not a map: sha256:2e64a0fabc73'
 kind: Secret
 metadata:
   name: opaque-string
```
</details>

<details><summary>apps/yml</summary>

```diff
--- a/apps/yml/core_v1_ConfigMap__yml.yaml
+++ b/apps/yml/core_v1_ConfigMap__yml.yaml
@@ -1,6 +1,6 @@
 apiVersion: v1
 data:
-  value: "1"
+  value: "2"
 kind: ConfigMap
 metadata:
   name: yml
```
</details>

<sub>run [42](https://github.com/o/r/actions/runs/42) · commit 0123456</sub>
