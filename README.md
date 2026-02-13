# 🔄 File Sync

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-file-sync**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-smb-server](https://github.com/AslamSys/nas-smb-server)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---

**Container:** `file-sync`  
**Stack:** Syncthing  
**Propósito:** Sincronização multiplataforma

---

## 📋 Propósito

Sync bidirecional de pastas entre NAS, PC, laptop, mobile. Peer-to-peer, sem cloud.

---

## 🎯 Features

- ✅ Sync P2P (sem servidor central)
- ✅ Versionamento de arquivos (histórico)
- ✅ Detecção de conflitos
- ✅ Criptografia TLS
- ✅ Selective sync (pastas específicas)
- ✅ Ignore patterns (.stignore)

---

## 🚀 Docker Compose

```yaml
file-sync:
  image: syncthing/syncthing:latest
  ports:
    - "8384:8384"  # WebUI
    - "22000:22000/tcp"  # Sync protocol
    - "22000:22000/udp"
    - "21027:21027/udp"  # Discovery
  volumes:
    - /hot-storage:/sync
    - ./config:/config
  environment:
    - PUID=1000
    - PGID=1000
  deploy:
    resources:
      limits:
        cpus: '0.4'
        memory: 512M
```

---

## ⚙️ Folders

```yaml
Documents:
  Path: /sync/documents
  Devices: PC, Laptop, NAS
  Versioning: Simple (30 days)

Photos:
  Path: /sync/photos
  Devices: NAS only (receive-only)
  Versioning: Staggered (90 days)

Work:
  Path: /sync/work
  Devices: Laptop, NAS
  Ignore: *.tmp, .git/
```

---

## 🔄 Changelog

### v1.0.0
- ✅ Syncthing latest
- ✅ Multi-device sync
- ✅ File versioning
