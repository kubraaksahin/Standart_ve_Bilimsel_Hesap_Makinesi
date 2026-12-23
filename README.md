# 🧮 Hesap Makinesi Uygulaması (.NET MAUI)

**.NET MAUI** ile geliştirilmiş, **Standart** ve **Bilimsel** hesap makinesi modları arasında `Shell` rotaları (`standard`, `scientific`) üzerinden geçiş sağlayan çapraz platform uygulama[cite: 21, 22, 24, 25, 27, 30].

> Not: Proje kaynak kodları `MauiApp3` ad alanı (namespace) ile oluşturulmuştur[cite: 21, 22, 23, 24, 25, 26, 27, 28, 29, 30].

## ✨ Özellikler

- **Mod Seçim Ekranı (`MainPage`):** Standart ve Bilimsel hesap makinesi sayfalarına yönlendirme butonları[cite: 24, 30].
- **Standart Hesap Makinesi (`CalculatorPage`):**
  - Dört işlem (`+`, `-`, `x`, `÷`), yüzde (`%`), çarpmaya göre ters (`1/x`), kare (`x²`) ve karekök (`²√x`) işlemleri.
  - Bellek işlemleri (`MC`, `MR`, `M+`, `M-`, `MS`, `Mv`) ve `M` bellek göstergesi[cite: 27, 28].
  - İşaret değiştirme (`+/-`), geri alma (`««`), `CE`/`C` temizleme ve geçmiş satırı (`lblHistory`)[cite: 27, 28].
- **Bilimsel Hesap Makinesi (`CalculatorBilimselPage`):**
  - Trigonometrik ve hiperbolik fonksiyonlar (`Sin`, `Cos`, `Tan`, `Hyp`, `Sec`, `Csc`, `Cot`).
  - `2ⁿᵈ` alternatif tuş katmanı ile `x²`/`x³`, `²√x`/`³√x`, `xʸ`/`yˣ`, `10ˣ`/`2ˣ`, `log`/`logᵧ(x)` ve `ln`/`eˣ` geçişleri[cite: 25, 26].
  - Mutlak değer (`|x|`), mod (`mod`), üstel (`exp`), parantez (`(`, `)`) ve bellek kontrolleri[cite: 25, 26].

## 🛠️ Kullanılan Teknolojiler

- **.NET MAUI** (`Microsoft.Maui.Controls`)
- **C#** & **XAML** (`GlobalXmlns.cs` ile global XML ad alanı tanımları)[cite: 25, 27, 29, 30]
- **AppShell Navigation** (`Routing.RegisterRoute` ile sayfa yönlendirme)[cite: 22, 23, 24]

## 📂 Proje Yapısı

```text
├── App.xaml / App.xaml.cs                      # Kaynak sözlükleri ve CreateWindow başlangıcı
├── AppShell.xaml / AppShell.xaml.cs            # Shell yapısı ve rota tanımları
├── GlobalXmlns.cs                              # Global XAML ad alanı tanımları
├── MainPage.xaml                               # Mod seçim ekranı
├── CalculatorPage.xaml / .cs                   # Standart hesap makinesi
└── CalculatorBilimselPage.xaml / .cs           # Bilimsel hesap makinesi
```[cite: 21, 22, 23, 24, 25, 26, 27, 28, 29, 30]

## 🚀 Kurulum ve Çalıştırma

1. Depoyu bilgisayarınıza klonlayın:
   ```bash
   git clone [https://github.com/KULLANICI_ADINIZ/hesap-makinesi-maui.git](https://github.com/KULLANICI_ADINIZ/hesap-makinesi-maui.git)
