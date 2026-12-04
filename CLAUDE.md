# zilfar

Hazırlayan: Mehmet Karadeniz, 2026-2027

## Sürüm numarası
Biçim `vX.Y` / `vX.Y.Z`, uygulamada görünür. Her değişiklikte artır ve aynı commit'e koy:
- **Küçük düzeltme** (hata, yazım, stil): `+0.0.1` → v1.2 → v1.2.1 → v1.2.2
- **Yeni içerik / özellik**: `+0.1`, düzeltme hanesi sıfırlanır → v1.2.2 → v1.3
- Sürüm tek yerde tutulur: `index.html` → iki `<h1>` içindeki `.surumEtiket` (ikisi aynı).

## Stil (Tailwind)
Tailwind CDN kullanılmaz; derlenmiş `tailwind.css` repoda. `index.html`'e yeni Tailwind sınıfı eklersen yeniden derle:
`npx tailwindcss@3 -i tailwind-kaynak.css -o tailwind.css --content index.html --minify`
