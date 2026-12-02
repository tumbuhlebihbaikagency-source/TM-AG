# TM-AG — Skill Tumbuh Agency

Kumpulan skill/instruksi kerja Tumbuh Agency dalam format `SKILL.md` (standar Agent Skills) supaya bisa dipakai di berbagai platform AI.

## Daftar skill
| Skill | Fungsi |
|---|---|
| [`boost-gmv-max-tumbuh`](skills/boost-gmv-max-tumbuh/SKILL.md) | Mingguan: cocokkan top 20 video TTMS, GMV Max per video, dan export Seller Center per brand; cari kandidat Creative Boost, permata tersembunyi, dan video laku organik yang belum disentuh GMV Max; tulis ke Master Sheet brand. |
| [`top30-video-ctor-gmv-tumbuh`](skills/top30-video-ctor-gmv-tumbuh/SKILL.md) | Ranking mingguan Top 30 video untuk diiklankan per brand dari 2 file Video Performance List (internal + afiliator), urut Pesanan (min 10 pesanan, CTOR >1%), jadi tab baru di Google Sheet brand. |

## Cara install
- **Claude (claude.ai / Claude Code):** salin folder skill (mis. `skills/boost-gmv-max-tumbuh/`) ke `~/.claude/skills/`, atau upload sebagai zip di Settings → Skills.
- **Google Antigravity / agent lain yang mendukung Agent Skills:** salin folder skill ke direktori skills workspace (mis. `.agent/skills/`) sesuai dokumentasi platform.
- **ChatGPT (Custom GPT / Project):** salin isi `SKILL.md` ke kolom *Instructions*, atau upload file-nya sebagai *Knowledge*.

> Catatan: skill ini memanggil tool TikTok Ads (GMV Max), browser (TTMS), dan Google Sheets. Di platform lain, tool tersebut harus tersedia (MCP/connector setara) agar alurnya jalan penuh.
