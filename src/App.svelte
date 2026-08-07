<script lang="ts">
  let mobileMenuOpen = $state(false)

  const stats = [
    { value: '89%', label: 'Remaja merasa cemas saat jauh dari gadget' },
    { value: '6.5', label: 'Jam rata-rata screen time harian remaja Indonesia' },
    { value: '3x', label: 'Risiko gangguan tidur pada pengguna gadget berlebih' },
    { value: '1000+', label: 'Peserta telah mengikuti program kami' },
  ]

  const features = [
    {
      title: 'Asesmen Mandiri',
      desc: 'Ukur tingkat kecanduan gadgetmu lewat kuesioner tervalidasi dan dapatkan hasil analisis personal.',
      icon: '📊',
    },
    {
      title: 'Pendampingan Konselor',
      desc: 'Sesi konsultasi 1-on-1 dengan psikolog dan konselor berpengalaman menangani kecanduan digital.',
      icon: '🧑‍⚕️',
    },
    {
      title: 'Tantangan Detoks 21 Hari',
      desc: 'Program bertahap dengan target harian untuk melatih kontrol diri terhadap penggunaan gadget.',
      icon: '📵',
    },
    {
      title: 'Komunitas Pendukung',
      desc: 'Bergabung dengan grup sebaya yang saling menyemangati dan berbagi progres setiap minggu.',
      icon: '🤝',
    },
    {
      title: 'Aktivitas Pengganti',
      desc: 'Kumpulan ide kegiatan offline yang seru untuk mengisi waktu luang tanpa layar.',
      icon: '🎨',
    },
    {
      title: 'Laporan Progres',
      desc: 'Pantau perkembanganmu lewat dashboard mingguan yang mudah dipahami orang tua dan peserta.',
      icon: '📈',
    },
  ]

  const steps = [
    { no: '01', title: 'Daftar & Isi Asesmen', desc: 'Isi formulir singkat untuk mengetahui tingkat ketergantunganmu pada gadget.' },
    { no: '02', title: 'Konsultasi Awal', desc: 'Bertemu konselor untuk menyusun rencana pemulihan yang sesuai kebutuhanmu.' },
    { no: '03', title: 'Jalani Program', desc: 'Ikuti sesi mingguan, tantangan harian, dan aktivitas komunitas secara konsisten.' },
    { no: '04', title: 'Evaluasi & Lanjut', desc: 'Pantau progres, rayakan pencapaian, dan pertahankan kebiasaan sehat jangka panjang.' },
  ]

  const testimonials = [
    {
      name: 'Rani, 17 tahun',
      text: 'Awalnya susah banget lepas dari HP, tapi setelah 3 minggu ikut program ini aku jadi lebih fokus belajar dan tidur lebih nyenyak.',
    },
    {
      name: 'Bu Sari, Orang tua peserta',
      text: 'Anak saya jadi lebih terbuka ngobrol sama keluarga. Program ini benar-benar membantu memulihkan kedekatan kami.',
    },
    {
      name: 'Dimas, 15 tahun',
      text: 'Komunitasnya seru, jadi nggak ngerasa sendirian waktu lagi susah nahan diri buat nggak main game terus.',
    },
  ]

  const faqs = [
    {
      q: 'Siapa saja yang bisa mengikuti program ini?',
      a: 'Program terbuka untuk remaja usia 12-19 tahun dan orang tua yang ingin mendampingi anak mengurangi kecanduan gadget.',
    },
    {
      q: 'Apakah program ini berbayar?',
      a: 'Tersedia paket gratis dengan akses dasar dan paket premium dengan pendampingan konselor personal.',
    },
    {
      q: 'Berapa lama program berlangsung?',
      a: 'Program inti berlangsung 21 hari, dengan opsi lanjutan untuk pendampingan jangka panjang selama 3 bulan.',
    },
    {
      q: 'Apakah sesi konsultasi dilakukan online?',
      a: 'Ya, seluruh sesi konsultasi dilakukan secara online melalui video call agar mudah diakses dari mana saja.',
    },
  ]

  let openFaq = $state<number | null>(0)
  function toggleFaq(i: number) {
    openFaq = openFaq === i ? null : i
  }
</script>

<div class="min-h-screen bg-slate-50 text-slate-800">
  <!-- Navbar -->
  <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/80 backdrop-blur">
    <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
      <a href="#top" class="flex items-center gap-2 text-lg font-bold text-emerald-600">
        <span class="text-2xl">🌿</span>
        LepasGadget
      </a>
      <div class="hidden items-center gap-8 md:flex">
        <a href="#program" class="text-sm font-medium text-slate-600 hover:text-emerald-600">Program</a>
        <a href="#cara-kerja" class="text-sm font-medium text-slate-600 hover:text-emerald-600">Cara Kerja</a>
        <a href="#testimoni" class="text-sm font-medium text-slate-600 hover:text-emerald-600">Testimoni</a>
        <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-emerald-600">FAQ</a>
      </div>
      <a
        href="#daftar"
        class="hidden rounded-full bg-emerald-600 px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition hover:bg-emerald-700 md:inline-block"
      >
        Gabung Sekarang
      </a>
      <button
        class="text-2xl text-slate-700 md:hidden"
        aria-label="Buka menu"
        onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
      >
        {mobileMenuOpen ? '✕' : '☰'}
      </button>
    </nav>
    {#if mobileMenuOpen}
      <div class="flex flex-col gap-4 border-t border-slate-200 bg-white px-6 py-4 md:hidden">
        <a href="#program" class="text-sm font-medium text-slate-600" onclick={() => (mobileMenuOpen = false)}>Program</a>
        <a href="#cara-kerja" class="text-sm font-medium text-slate-600" onclick={() => (mobileMenuOpen = false)}>Cara Kerja</a>
        <a href="#testimoni" class="text-sm font-medium text-slate-600" onclick={() => (mobileMenuOpen = false)}>Testimoni</a>
        <a href="#faq" class="text-sm font-medium text-slate-600" onclick={() => (mobileMenuOpen = false)}>FAQ</a>
        <a
          href="#daftar"
          class="rounded-full bg-emerald-600 px-5 py-2.5 text-center text-sm font-semibold text-white"
          onclick={() => (mobileMenuOpen = false)}
        >
          Gabung Sekarang
        </a>
      </div>
    {/if}
  </header>

  <!-- Hero -->
  <section id="top" class="relative overflow-hidden bg-gradient-to-b from-emerald-50 to-slate-50 px-6 py-20 md:py-28">
    <div class="mx-auto grid max-w-6xl items-center gap-12 md:grid-cols-2">
      <div>
        <span class="inline-block rounded-full bg-emerald-100 px-4 py-1.5 text-sm font-semibold text-emerald-700">
          Program Pemulihan Digital #1
        </span>
        <h1 class="mt-5 text-4xl font-bold leading-tight text-slate-900 md:text-5xl">
          Saatnya Lepas dari <span class="text-emerald-600">Kecanduan Gadget</span>,
          Raih Hidup Lebih Bermakna
        </h1>
        <p class="mt-5 text-lg text-slate-600">
          Ikuti program terstruktur bersama konselor profesional dan komunitas suportif untuk membangun
          kembali kontrol diri, kualitas tidur, dan hubungan sosial yang sehat.
        </p>
        <div class="mt-8 flex flex-col gap-4 sm:flex-row">
          <a
            href="#daftar"
            class="rounded-full bg-emerald-600 px-7 py-3.5 text-center text-base font-semibold text-white shadow-lg shadow-emerald-600/20 transition hover:bg-emerald-700"
          >
            Mulai Program Sekarang
          </a>
          <a
            href="#cara-kerja"
            class="rounded-full border border-slate-300 px-7 py-3.5 text-center text-base font-semibold text-slate-700 transition hover:bg-slate-100"
          >
            Pelajari Cara Kerjanya
          </a>
        </div>
        <p class="mt-4 text-sm text-slate-500">Gratis untuk mulai · Tanpa kartu kredit</p>
      </div>
      <div class="relative">
        <div class="rounded-3xl bg-white p-8 shadow-xl ring-1 ring-slate-200">
          <div class="flex items-center justify-between">
            <h3 class="font-semibold text-slate-800">Screen Time Hari Ini</h3>
            <span class="text-xs font-medium text-rose-500">Sebelum</span>
          </div>
          <p class="mt-2 text-4xl font-bold text-rose-500">7j 42m</p>
          <div class="mt-3 h-2 w-full rounded-full bg-slate-100">
            <div class="h-2 w-[85%] rounded-full bg-rose-400"></div>
          </div>
          <div class="mt-6 flex items-center justify-between">
            <h3 class="font-semibold text-slate-800">Setelah 21 Hari Program</h3>
            <span class="text-xs font-medium text-emerald-600">Sesudah</span>
          </div>
          <p class="mt-2 text-4xl font-bold text-emerald-600">2j 15m</p>
          <div class="mt-3 h-2 w-full rounded-full bg-slate-100">
            <div class="h-2 w-[25%] rounded-full bg-emerald-500"></div>
          </div>
          <div class="mt-6 rounded-xl bg-emerald-50 p-4 text-sm text-emerald-700">
            🎉 Rata-rata peserta menurunkan screen time hingga <strong>65%</strong>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Stats -->
  <section class="border-y border-slate-200 bg-white px-6 py-14">
    <div class="mx-auto grid max-w-6xl grid-cols-2 gap-8 md:grid-cols-4">
      {#each stats as stat}
        <div class="text-center">
          <p class="text-3xl font-bold text-emerald-600 md:text-4xl">{stat.value}</p>
          <p class="mt-2 text-sm text-slate-500">{stat.label}</p>
        </div>
      {/each}
    </div>
  </section>

  <!-- Program / Features -->
  <section id="program" class="px-6 py-24">
    <div class="mx-auto max-w-6xl">
      <div class="mx-auto max-w-2xl text-center">
        <h2 class="text-3xl font-bold text-slate-900 md:text-4xl">Apa yang Kamu Dapatkan</h2>
        <p class="mt-4 text-slate-600">
          Program dirancang oleh psikolog klinis untuk membantumu membangun kebiasaan digital yang sehat, tahap demi tahap.
        </p>
      </div>
      <div class="mt-14 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
        {#each features as feature}
          <div class="rounded-2xl border border-slate-200 bg-white p-6 transition hover:-translate-y-1 hover:shadow-lg">
            <div class="flex h-12 w-12 items-center justify-center rounded-xl bg-emerald-100 text-2xl">
              {feature.icon}
            </div>
            <h3 class="mt-4 text-lg font-semibold text-slate-900">{feature.title}</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-600">{feature.desc}</p>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- Cara Kerja -->
  <section id="cara-kerja" class="bg-slate-900 px-6 py-24 text-white">
    <div class="mx-auto max-w-6xl">
      <div class="mx-auto max-w-2xl text-center">
        <h2 class="text-3xl font-bold md:text-4xl">Cara Kerja Program</h2>
        <p class="mt-4 text-slate-300">Empat langkah sederhana menuju hidup yang lebih seimbang.</p>
      </div>
      <div class="mt-14 grid gap-8 md:grid-cols-4">
        {#each steps as step, i}
          <div class="relative">
            <p class="text-5xl font-bold text-emerald-500/40">{step.no}</p>
            <h3 class="mt-3 text-lg font-semibold">{step.title}</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-300">{step.desc}</p>
            {#if i < steps.length - 1}
              <div class="mt-6 hidden h-px w-full bg-slate-700 md:block"></div>
            {/if}
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- Testimoni -->
  <section id="testimoni" class="px-6 py-24">
    <div class="mx-auto max-w-6xl">
      <div class="mx-auto max-w-2xl text-center">
        <h2 class="text-3xl font-bold text-slate-900 md:text-4xl">Kata Mereka yang Telah Berhasil</h2>
        <p class="mt-4 text-slate-600">Ribuan peserta telah merasakan perubahan nyata bersama program ini.</p>
      </div>
      <div class="mt-14 grid gap-6 md:grid-cols-3">
        {#each testimonials as t}
          <div class="rounded-2xl bg-white p-6 shadow-sm ring-1 ring-slate-200">
            <p class="text-amber-400">★★★★★</p>
            <p class="mt-4 text-sm leading-relaxed text-slate-600">"{t.text}"</p>
            <p class="mt-4 text-sm font-semibold text-slate-900">{t.name}</p>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq" class="bg-white px-6 py-24">
    <div class="mx-auto max-w-3xl">
      <h2 class="text-center text-3xl font-bold text-slate-900 md:text-4xl">Pertanyaan Umum</h2>
      <div class="mt-10 flex flex-col gap-3">
        {#each faqs as faq, i}
          <div class="rounded-xl border border-slate-200">
            <button
              class="flex w-full items-center justify-between px-5 py-4 text-left font-medium text-slate-800"
              onclick={() => toggleFaq(i)}
            >
              {faq.q}
              <span class="ml-4 text-emerald-600">{openFaq === i ? '−' : '+'}</span>
            </button>
            {#if openFaq === i}
              <p class="px-5 pb-4 text-sm leading-relaxed text-slate-600">{faq.a}</p>
            {/if}
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section id="daftar" class="px-6 py-24">
    <div class="mx-auto max-w-4xl rounded-3xl bg-emerald-600 px-8 py-16 text-center text-white">
      <h2 class="text-3xl font-bold md:text-4xl">Mulai Perjalanan Bebas Gadget Hari Ini</h2>
      <p class="mx-auto mt-4 max-w-xl text-emerald-50">
        Daftarkan dirimu atau anggota keluargamu sekarang. Konsultasi awal gratis untuk 100 pendaftar pertama bulan ini.
      </p>
      <form class="mx-auto mt-8 flex max-w-md flex-col gap-3 sm:flex-row" onsubmit={(e) => e.preventDefault()}>
        <input
          type="email"
          required
          placeholder="Masukkan email kamu"
          class="w-full rounded-full border-0 px-5 py-3.5 text-sm text-slate-800 placeholder-slate-400 focus:outline-none focus:ring-4 focus:ring-emerald-300"
        />
        <button
          type="submit"
          class="rounded-full bg-slate-900 px-6 py-3.5 text-sm font-semibold text-white transition hover:bg-slate-800"
        >
          Daftar Gratis
        </button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="border-t border-slate-200 bg-slate-50 px-6 py-10">
    <div class="mx-auto flex max-w-6xl flex-col items-center justify-between gap-4 text-sm text-slate-500 md:flex-row">
      <p class="flex items-center gap-2 font-semibold text-slate-700">
        <span class="text-xl">🌿</span> LepasGadget
      </p>
      <p>© 2026 LepasGadget. Program Pemulihan Kecanduan Digital.</p>
      <div class="flex gap-4">
        <a href="#top" class="hover:text-emerald-600">Kembali ke atas</a>
      </div>
    </div>
  </footer>
</div>
