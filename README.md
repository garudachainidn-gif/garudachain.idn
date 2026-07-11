# Garuda Chain . Registry Publik

Repositori resmi metadata jaringan **Garuda Chain Mainnet** untuk pendaftaran di [ChainList](https://chainlist.org/) dan [chainid.network](https://chainid.network/).

| Field | Nilai |
|-------|--------|
| Chain ID | **8846** (`0x228E`) |
| Nama | Garuda Chain Mainnet |
| Native | GDC (18 desimal) |
| RPC | `https://rpc.garudachain.id` · `https://rpc2.garudachain.id` |
| Explorer | https://explorer.garudachain.id |
| Website | https://garudachain.id |

## Folder `ethereum-lists/`

File siap salin ke fork [ethereum-lists/chains](https://github.com/ethereum-lists/chains):

- `ethereum-lists/eip155-8846.json` → `_data/chains/eip155-8846.json`
- `ethereum-lists/icons/garuda.json` → `_data/icons/garuda.json`

Lihat `SUBMIT.md` untuk langkah PR (identitas organisasi Garuda Chain saja).

## Verifikasi

```bash
cast chain-id --rpc-url https://rpc.garudachain.id
# 8846
```

Metadata mirror: https://explorer.garudachain.id/eip155-8846.json
