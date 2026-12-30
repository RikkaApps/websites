From a9fdffcc9bc4249493958a04275861ec96d746ed Mon Sep 17 00:00:00 2001
From: Edgar Manuel Ruiz Arias
 <279256497+Edgarruiz8585@users.noreply.github.com>
Date: Wed, 30 Dec 2026 02:28:05 +0000
Subject: [PATCH 1/4] Create README.md

---
 README.md | 22 ++++++++++++++++++++++
 1 file changed, 22 insertions(+)
 create mode 100644 README.md

diff --git a/README.md b/README.md
new file mode 100644
index 000000000..264cb0d55
--- /dev/null
+++ b/README.md
@@ -0,0 +1,22 @@
+---
+home: true
+heroImage: /logo.png
+actionText: Download
+actionLink: /download.html
+secondaryActionText: Learn more
+secondaryActionLink: /guide/
+features:
+- title: Access hidden permission mechanism
+  details: Control permissions (partial) by modifying hidden appops settings with App Ops.
+- title: Excellent user experience
+  details: Provides a beautiful and friendly user interface. App Ops does a lot of effort in many places to reduce the difficulty of use.
+- title: Works without root
+  details: Provides a variety of working modes that only require adb.
+- title: Follow the latest Android system
+  details: Support features from newer Android version, even the beta version will be supported in a few days.
+- title: Detailed help
+  details: Provide detailed help documents.
+- title: Provides advanced features
+  details: Easy to use with features such as templates, backup and recover.
+footer: Copyright © 2019 Edgarruiz8585 
+---

From 71c9cfa815fd6482f263a81206819d86dafb40ad Mon Sep 17 00:00:00 2001
From: Edgar Manuel Ruiz Arias
 <279256497+Edgarruiz8585@users.noreply.github.com>
Date: Tue, 29 Dec 2026 20:37:00 -0600
Subject: [PATCH 2/4] Update README.md

---
 README.md | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)

diff --git a/README.md b/README.md
index 264cb0d55..d17c41585 100644
--- a/README.md
+++ b/README.md
@@ -1,4 +1,6 @@
----
+
+
+[![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml(https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)]([![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml)---
 home: true
 heroImage: /logo.png
 actionText: Download

From fc002de7f50a9b6c06ae1e5c73dc1691bd8121c1 Mon Sep 17 00:00:00 2001
From: Edgar Manuel Ruiz Arias
 <279256497+Edgarruiz8585@users.noreply.github.com>
Date: Tue, 29 Dec 2026 20:44:24 -0600
Subject: [PATCH 3/4] Correct CodeQL badge links in README

Fix badge link formatting in README.md
---
 README.md | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)

diff --git a/README.md b/README.md
index d17c41585..7e4a99ae9 100644
--- a/README.md
+++ b/README.md
@@ -1,6 +1,8 @@
 
 
-[![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml(https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)]([![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml)---
+[![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml)(https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)!]]---
+
+ [![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml)---
 home: true
 heroImage: /logo.png
 actionText: Download

From 187cd3683758a06bce1e7f3da1b420cdee9d59ac Mon Sep 17 00:00:00 2001
From: Edgar Manuel Ruiz Arias
 <279256497+Edgarruiz8585@users.noreply.github.com>
Date: Tue, 29 Dec 2026 20:48:50 -0600
Subject: [PATCH 4/4] Update dependabot.yml

---
 .github/dependabot.yml | 217 +++++++++++++++++++++++++++++++++++++++++
 1 file changed, 217 insertions(+)

diff --git a/.github/dependabot.yml b/.github/dependabot.yml
index db61e5d82..ca737edb1 100644
--- a/.github/dependabot.yml
+++ b/.github/dependabot.yml
@@ -12,3 +12,220 @@ updates:
     directory: "/"
     schedule:
       interval: "daily"
+{
+  "spdxVersion": "SPDX-2.3",
+  "dataLicense": "CC0-1.0",
+  "SPDXID": "SPDXRef-DOCUMENT",
+  "name": "com.github.Edgarruiz8585/websites",
+  "documentNamespace": "https://spdx.org/spdxdocs/protobom/f7bd48db-eac1-45fb-8fd0-9b70eaaac0b4",
+  "creationInfo": {
+    "creators": [
+      "Tool: protobom-v0.0.0-20261218144205-d89a81ef7e77+dirty",
+      "Tool: GitHub.com-Dependency-Graph"
+    ],
+    "created": "2026-12-30T02:29:31Z"
+  },
+  "packages": [
+    {
+      "name": "vuepress-plugin-sitemap",
+      "SPDXID": "SPDXRef-npm-vuepress-plugin-sitemap-2.3.1-00f5fa",
+      "versionInfo": "^2.3.1",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/vuepress-plugin-sitemap@%5E2.3.1"
+        }
+      ]
+    },
+    {
+      "name": "moment",
+      "SPDXID": "SPDXRef-npm-moment-2.29.1-6177bb",
+      "versionInfo": "^2.29.1",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/moment@%5E2.29.1"
+        }
+      ]
+    },
+    {
+      "name": "vuepress",
+      "SPDXID": "SPDXRef-npm-vuepress-1.8.2-66bf56",
+      "versionInfo": "^1.8.2",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/vuepress@%5E1.8.2"
+        }
+      ]
+    },
+    {
+      "name": "vuepress-plugin-clean-urls",
+      "SPDXID": "SPDXRef-npm-vuepress-plugin-clean-urls-1.1.2-9963aa",
+      "versionInfo": "^1.1.2",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/vuepress-plugin-clean-urls@%5E1.1.2"
+        }
+      ]
+    },
+    {
+      "name": "esm",
+      "SPDXID": "SPDXRef-npm-esm-3.2.25-85a18b",
+      "versionInfo": "^3.2.25",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/esm@%5E3.2.25"
+        }
+      ]
+    },
+    {
+      "name": "moment",
+      "SPDXID": "SPDXRef-npm-moment-2.24.0-aeca91",
+      "versionInfo": "^2.24.0",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/moment@%5E2.24.0"
+        }
+      ]
+    },
+    {
+      "name": "request-promise",
+      "SPDXID": "SPDXRef-npm-request-promise-4.2.5-4472e1",
+      "versionInfo": "^4.2.5",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "ISC",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/request-promise@%5E4.2.5"
+        }
+      ]
+    },
+    {
+      "name": "vuepress",
+      "SPDXID": "SPDXRef-npm-vuepress-1.2.0-3a02e5",
+      "versionInfo": "^1.2.0",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/vuepress@%5E1.2.0"
+        }
+      ]
+    },
+    {
+      "name": "vuepress-plugin-sitemap",
+      "SPDXID": "SPDXRef-npm-vuepress-plugin-sitemap-2.3.1-efdf16",
+      "versionInfo": "^2.3.1",
+      "downloadLocation": "NOASSERTION",
+      "filesAnalyzed": false,
+      "licenseConcluded": "MIT",
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:npm/vuepress-plugin-sitemap@%5E2.3.1"
+        }
+      ]
+    },
+    {
+      "name": "com.github.Edgarruiz8585/websites",
+      "SPDXID": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "versionInfo": "master",
+      "downloadLocation": "git+https://github.com/Edgarruiz8585/websites",
+      "filesAnalyzed": false,
+      "externalRefs": [
+        {
+          "referenceCategory": "PACKAGE-MANAGER",
+          "referenceType": "purl",
+          "referenceLocator": "pkg:github/Edgarruiz8585/websites@master"
+        }
+      ]
+    }
+  ],
+  "relationships": [
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-vuepress-plugin-sitemap-2.3.1-00f5fa",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-moment-2.29.1-6177bb",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-vuepress-1.8.2-66bf56",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-vuepress-plugin-clean-urls-1.1.2-9963aa",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-esm-3.2.25-85a18b",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-moment-2.24.0-aeca91",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-request-promise-4.2.5-4472e1",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-vuepress-1.2.0-3a02e5",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relatedSpdxElement": "SPDXRef-npm-vuepress-plugin-sitemap-2.3.1-efdf16",
+      "relationshipType": "DEPENDS_ON"
+    },
+    {
+      "spdxElementId": "SPDXRef-DOCUMENT",
+      "relatedSpdxElement": "SPDXRef-github-Edgarruiz8585-websites-master-9cb8d7",
+      "relationshipType": "DESCRIBES"
+    }
+  ]
+}

[![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml)(https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)!]]---

 [![codeql](https://github.com/vuepress/core/actions/workflows/codeql.yml/badge.svg)](https://github.com/vuepress/core/actions/workflows/codeql.yml)---
home: true
heroImage: /logo.png
actionText: Download
actionLink: /download.html
secondaryActionText: Learn more
secondaryActionLink: /guide/
features:
- title: Access hidden permission mechanism
  details: Control permissions (partial) by modifying hidden appops settings with App Ops.
- title: Excellent user experience
  details: Provides a beautiful and friendly user interface. App Ops does a lot of effort in many places to reduce the difficulty of use.
- title: Works without root
  details: Provides a variety of working modes that only require adb.
- title: Follow the latest Android system
  details: Support features from newer Android version, even the beta version will be supported in a few days.
- title: Detailed help
  details: Provide detailed help documents.
- title: Provides advanced features
  details: Easy to use with features such as templates, backup and recover.
footer: Copyright © 2019 Edgarruiz8585 <ruizariasedgarmanuel@gmail.com>.
---
