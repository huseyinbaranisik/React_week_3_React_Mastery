<img src="docs/hero.png" alt="React Mastery: learn React one lesson at a time. Left: the title and three facts, 20 lessons, 100 quiz questions and 3 tracks. Right: the real course dashboard with the lesson list in the sidebar and cards for the three tracks." width="100%">

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#known-limits">Known limits</a> ·
  <a href="#türkçe">Türkçe</a>
</p>

**React Mastery** is a web app for learning React step by step. Each lesson has a short explanation, example code, a small coding task and a five-question quiz. Finish all 20 lessons and the app gives you a certificate. The lessons are in Turkish.

**Built with:** React 18 · TypeScript · Vite · React Router · Tailwind CSS · shadcn/ui · Framer Motion. **Course:** React, week 3.

## Demo

<p align="center"><img src="docs/screens.png" alt="Fig. 1: two real screens. The landing page with the headline and three feature cards, and the first lesson with the live playground showing a correct answer and the start of the quiz." width="100%"></p>

<p align="center"><sub><b>Fig. 1</b> · The landing page and the first lesson after a correct playground answer, captured from a local build.</sub></p>

## What it does

<table>
  <tr><td><b>Lessons</b></td><td>20 lessons in three tracks: Core Concepts (8), Hooks (6) and Advanced (6).</td></tr>
  <tr><td><b>Example code</b></td><td>Each lesson shows highlighted example code with a copy button.</td></tr>
  <tr><td><b>Playground</b></td><td>A small task with starter code. <b>Çalıştır</b> checks your answer and shows the expected output when it passes.</td></tr>
  <tr><td><b>Quiz</b></td><td>Five multiple-choice questions per lesson, 100 in total.</td></tr>
  <tr><td><b>Progress</b></td><td>A lesson counts as done after the task and the quiz. Progress shows in the header, the sidebar and the profile page.</td></tr>
  <tr><td><b>Certificate</b></td><td>Unlocks once all 20 lessons are done.</td></tr>
  <tr><td><b>Look</b></td><td>Light and dark themes, a collapsible sidebar, lesson search and page transitions.</td></tr>
</table>

## How it works

All lesson content, tasks and quiz questions are in [`src/data/lessons.ts`](src/data/lessons.ts). Routes are set in `src/App.tsx`: `/` for the landing page, `/egitim` for the course dashboard, `/egitim/:slug` for a lesson, plus `/profil`, `/sertifika`, `/giris` and `/kayit`. Completed lessons, the user name and the sidebar state are saved in `localStorage` through a small `useLocalStorage` hook.

## Run it

```bash
git clone https://github.com/huseyinbaranisik/React_week_3_React_Mastery.git
cd React_week_3_React_Mastery
npm install
npm run dev
```

The app opens at `http://localhost:5173`.

## Known limits

- The playground does not run your code. It passes if the code contains the expected output text, or if you added more than 10 characters and the code looks like React (for example it has `return` or `useState`).
- Sign-up and sign-in are only screens. There is no account system or password check, and progress lives in your browser.
- The certificate checks the lesson count in `localStorage`, so it is not proof of anything outside this browser.

---

## Türkçe

**React Mastery**, React'i adım adım öğrenmek için bir web uygulaması. Her derste kısa bir anlatım, örnek kod, küçük bir kodlama görevi ve beş soruluk bir quiz var. 20 dersin hepsini bitirince uygulama bir sertifika verir.

**Teknoloji:** React 18 · TypeScript · Vite · React Router · Tailwind CSS · shadcn/ui · Framer Motion. **Ders:** React, 3. hafta.

### Demo

Şekil 1'de yerel derlemeden alınan iki ekran var: açılış sayfası ve playground'da doğru cevap verildikten sonraki ilk ders.

### Neler yapıyor

- **Dersler:** Üç bölümde 20 ders: Temel Kavramlar (8), Hook'lar (6) ve İleri Seviye (6).
- **Örnek kod:** Her derste renklendirilmiş örnek kod ve kopyalama butonu.
- **Playground:** Başlangıç koduyla küçük bir görev. **Çalıştır** cevabı kontrol eder, geçince beklenen çıktıyı gösterir.
- **Quiz:** Her derste beş çoktan seçmeli soru, toplam 100 soru.
- **İlerleme:** Görev ve quiz bitince ders tamamlanmış sayılır. İlerleme üst çubukta, kenar menüde ve profil sayfasında görünür.
- **Sertifika:** 20 dersin hepsi bitince açılır.
- **Görünüm:** Açık ve koyu tema, daraltılabilir kenar menü, ders arama ve sayfa geçişleri.

### Nasıl çalışıyor

Tüm ders içerikleri, görevler ve quiz soruları [`src/data/lessons.ts`](src/data/lessons.ts) dosyasında. Sayfalar `src/App.tsx` içinde tanımlı: açılış için `/`, kurs paneli için `/egitim`, ders için `/egitim/:slug`, ayrıca `/profil`, `/sertifika`, `/giris` ve `/kayit`. Tamamlanan dersler, kullanıcı adı ve kenar menü durumu küçük bir `useLocalStorage` hook'u ile `localStorage`'a kaydedilir.

### Çalıştır

```bash
git clone https://github.com/huseyinbaranisik/React_week_3_React_Mastery.git
cd React_week_3_React_Mastery
npm install
npm run dev
```

Uygulama `http://localhost:5173` adresinde açılır.

### Bilinen sınırlar

- Playground kodu çalıştırmaz. Kod beklenen çıktı metnini içeriyorsa ya da 10 karakterden fazla eklenmiş ve React'e benziyorsa (örneğin `return` ya da `useState` varsa) geçer.
- Kayıt ve giriş yalnızca ekran. Hesap sistemi ya da şifre kontrolü yok, ilerleme tarayıcıda tutulur.
- Sertifika `localStorage`'daki ders sayısına bakar, bu tarayıcı dışında bir kanıt değildir.
