# 🧠 Mixture of Experts (MoE) Mimarileri İncelemesi

**Bağımsız Literatür İncelemesi / Öğrenme Çalışması** — Utku Tokmak, 2026

> Bu çalışma orijinal bir araştırma değildir; güncel/ileri seviye yapay zekâ mimarilerini takip etmek
> amacıyla yürüttüğüm bağımsız bir literatür inceleme ve öğrenme çalışmasıdır.

## Amaç

Trilyon parametreli büyük dil modellerinin hesaplama maliyetini düşürmek için kullanılan "seyrek"
(sparse) Mixture-of-Experts mimarilerinin nasıl çalıştığını ve hangi tasarım kararlarının modern yapay
zekâ mimarilerini şekillendirdiğini incelemek.

## Kapsam

- Router (yönlendirici) mekanizması ve uzmanlar arası dinamik yönlendirme
- Uzman blokları (experts) ve aktif/inaktif parametre oranının hesaplama-performans dengesine etkisi
- Seyrek aktivasyonun (sparse activation) eğitim ve çıkarım (inference) maliyetine etkisi
- MoE mimarisinin geleneksel yoğun (dense) transformer mimarileriyle karşılaştırması

## Sonuç

Router mekanizması, uzmanlar arası yönlendirme ve seyrek aktivasyonun hesaplama-performans dengesini
nasıl iyileştirdiğine dair kapsamlı bir kavramsal harita çıkarıldı.

## Dosyalar

- `MoE_Incelemesi.pdf` — Görsel özet/rapor
