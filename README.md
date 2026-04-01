# Erdağı Yedekleme Deposu

Bu repo, Erdağı web sitesinin otomatik veritabanı ve görsel yedeklerini içerir.

## Klasör Yapısı

- `db/` — Şifreli PostgreSQL dump dosyaları (`.dump.gz.gpg`)
- `images/` — Ürün görseli arşivleri (`.tar.gz`)

## Geri Yükleme

### Veritabanı
```bash
# 1. Şifreyi çöz
gpg --decrypt erdagi_...dump.gz.gpg | gunzip > restore.dump

# 2. PostgreSQL'e yükle
pg_restore --clean --host=127.0.0.1 --username=erdagi_user --dbname=erdagi_db restore.dump
```

### Görseller
```bash
tar -xzf product-images-YYYYMMDD.tar.gz -C /path/to/project/public/
```
