---
type: research-source
item_id: 3875
title: "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
source: "rss:Kubernetes Blog"
published: "2026-12-18T18:30:00+00:00"
first_seen: "2026-12-20"
review_status: "pending"
canonical_key: "url:7ccde7e8bd96c4c3d1b52d658b1d73dd08dc50c30b865ccb48e4c689381a2270"
url: "https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/"
generated_by: codex-research-db
aliases:
  - "Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files"
topics:
  - "kubernetes"
  - "cloud-infrastructure"
---

# Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files

[원문 열기](https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/)

## 연결

- 주제: [[vault/Topics/Kubernetes]], [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-20|2026-12-20]]
- 수집 채널: `rss:Kubernetes Blog`
- 검토 상태: `pending`
- Zotero: created (`QEUUCDP6`)
- 발행일: 2026-12-18T18:30:00+00:00
- 식별자: `url:7ccde7e8bd96c4c3d1b52d658b1d73dd08dc50c30b865ccb48e4c689381a2270`

## 요약·초록

With the recent release Kubernetes v1.38, file user ownership (UID) fields for configMap , secret , downwardAPI and projected volumes were promoted to beta. This feature is enabled by default via the AtomicWriteVolumeUserFields feature gate. The problem Many popular software requires strict file ownerships, such as MongoDB replica set key files and SSHD host keys . The existing implementation creates files owned by root and therefore not satisfying such ownership requirements. A known workaround involves running initContainers as root to perform chown . However, this workaround is not feasible in clusters that enforce Pods to meet the restricted Pod Security Standard. Requiring that Pods meet the restricted standard means that all of their containers, even init containers and sidecars, must run as non-root and drop all capabilities, therefore rendering the workaround impossible. Even in less hardened clusters, this init containers workaround still adds unnecessary friction and maintenance overhead. How it works When defaultUser is specified at the volume level, it sets the owner UID for all its data files at creation time. At the item level, the user field controls owner UID of an individual file and takes precedence over defaultUser . The following example demonstrates how the file owner UIDs are determined by the new user fields. apiVersion : v1 kind : Pod metadata : name : volume-user-fields-example spec : containers : - name : test image : busybox:1.28 command : [ 'sh' , '-c' , 'echo "The app is running!" && tail -f /dev/null' ] volumeMounts : - name : vol-a mountPath : /mnt/volA - name : vol-b mountPath : /mnt/volB - name : vol-c mountPath : /mnt/volC volumes : - name : vol-a configMap : defaultUser : 1000 name : cm1 items : - key : foo # Owner=defaultUser path : foo - key : bar # Owner=user path : bar user : 1001 - name : vol-b secret : # Owner=defaultUser defaultUser : 1000 secretName : secret1 - name : vol-c projected : sources : - secret : name : secret2 items : - key : moo # Owner=root path : moo - key : baa # Owner=user path : baa user : 1000 How can I learn more? Please refer to the User ownership (UID) section of the Volumes documentation. You can also read the enhancement proposal, KEP-5936 .

## 내 메모
