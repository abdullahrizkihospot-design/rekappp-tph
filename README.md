<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rekap Janjangan TPH</title>
  <link rel="manifest" href="manifest.json" />
  <meta name="theme-color" content="#1b5e20" />
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; padding: 14px; background: #f2f5f2; color: #1e2920; }
    .wrap { max-width: 680px; margin: 0 auto; }
    .brand-header { display: flex; align-items: center; gap: 10px; margin: 0 0 12px; }
    .brand-logo { height: 42px; width: auto; object-fit: contain; flex-shrink: 0; }
    .brand-title { font-size: 20px; margin: 0; color: #1b5e20; line-height: 1.2; }
    .brand-sub { font-size: 12px; color: #475569; margin-top: 2px; }
    .card { background: #fff; border-radius: 12px; padding: 14px; margin-bottom: 12px; box-shadow: 0 2px 6px rgba(0,0,0,.06); }
    label { display: block; font-size: 13px; font-weight: 600; margin: 10px 0 4px; }
    input, textarea, select, button { width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #cbd5e1; font-size: 14px; background: #fff; }
    .row2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .row3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; }
    .loc { display: grid; grid-template-columns: 1fr auto; gap: 8px; }
    .loc button { width: auto; margin: 0; background: #334155; color: #fff; border: none; }
    button { border: none; font-weight: 600; cursor: pointer; margin-top: 10px; }
    .btn-save { background: #1b5e20; color: #fff; }
    .btn-cancel { background: #e2e8f0; color: #0f172a; display: none; }
    .tools { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    .btn-wa { background: #15803d; color: #fff; margin: 0; }
    .btn-share { background: #0284c7; color: #fff; margin: 0; }
    .btn-pdf { background: #0f766e; color: #fff; margin: 0; }
    .btn-io { background: #475569; color: #fff; margin: 0; }
    .rekap { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; text-align: center; background: #e8f5e9; border: 1px solid #a5d6a7; border-radius: 10px; padding: 10px; margin-bottom: 12px; font-size: 14px; font-weight: 700; color: #1b5e20; }
    .rekap small { font-size: 11px; font-weight: 600; opacity: .85; }
    .badge { display: inline-block; background: #e8f5e9; color: #1b5e20; padding: 4px 8px; border-radius: 6px; font-size: 12px; font-weight: 600; margin: 6px 4px 0 0; }
    .meta { font-size: 12px; color: #64748b; }
    .entry img, #preview { width: 100%; max-height: 280px; object-fit: contain; background: #f8fafc; border-radius: 8px; margin-top: 8px; }
    #preview { display: none; max-height: 180px; }
    .actions { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }
    .actions button { width: auto; margin: 0; padding: 6px 12px; font-size: 12px; }
    .btn-share-item { background: #dcfce7; color: #166534; }
    .btn-edit { background: #fef3c7; color: #92400e; }
    .btn-del { background: #fee2e2; color: #b91c1c; }
    .toast { position: fixed; left: 50%; bottom: 18px; transform: translateX(-50%); background: #0f172a; color: #fff; padding: 8px 14px; border-radius: 999px; font-size: 13px; display: none; z-index: 99; }
    .print-header { display: none; }
    @media print {
      @page { size: A4 portrait; margin: 8mm; }
      body { background: #fff; padding: 0; }
      .wrap { max-width: 100%; }
      .no-print, .toast { display: none !important; }
      .print-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px; padding-bottom: 6px; border-bottom: 1px solid #cbd5e1; }
      .print-brand { display: flex; align-items: center; gap: 8px; }
      .print-brand img { height: 34px; width: auto; object-fit: contain; }
      .print-title { font-size: 14px; font-weight: 700; color: #1b5e20; }
      .print-date { font-size: 11px; color: #475569; }
      .rekap { margin-bottom: 8px; padding: 8px; }
      #listLaporan { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
      .card { box-shadow: none; border: 1px solid #cbd5e1; margin-bottom: 0; padding: 10px; break-inside: avoid; }
      .entry img { max-height: 210px; object-fit: contain; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="brand-header no-print">
      <img id="logoWeb" class="brand-logo" alt="Kurnia Sawit Lestari" />
      <div>
        <h1 class="brand-title">Rekap Janjangan TPH</h1>
        <div class="brand-sub">Kurnia Sawit Lestari</div>
      </div>
    </div>

    <div class="print-header">
      <div class="print-brand">
        <img id="logoPrint" alt="Kurnia Sawit Lestari" />
        <div class="print-title">Rekap Janjangan TPH</div>
      </div>
      <div class="print-date" id="printDate"></div>
    </div>

    <div class="card no-print">
      <form id="formTph">
        <div class="row2">
          <div>
            <label>Tanggal</label>
            <input type="date" id="tanggal" required />
          </div>
          <div>
            <label>Pilih TPH</label>
            <select id="tphSelect">
              <option value="TPH 1">TPH 1</option>
              <option value="TPH 2">TPH 2</option>
              <option value="TPH 3">TPH 3</option>
              <option value="TPH 4">TPH 4</option>
              <option value="TPH 5">TPH 5</option>
              <option value="TPH 6">TPH 6</option>
              <option value="TPH 7">TPH 7</option>
              <option value="TPH 8">TPH 8</option>
              <option value="TPH 9">TPH 9</option>
              <option value="TPH 10">TPH 10</option>
              <option value="MANUAL">Manual (ketik sendiri)</option>
            </select>
          </div>
        </div>

        <div id="wrapManual" style="display:none;">
          <label>Lokasi / TPH Manual</label>
          <input type="text" id="tphManual" placeholder="Cth: TPH 1 / Pinggir Sungai" />
        </div>

        <label>Lokasi / Koordinat</label>
        <div class="loc">
          <input type="text" id="lokasi" placeholder="Cth: Pinggir Sungai / -1.65, 102.45" />
          <button type="button" id="btnLokasi">Ambil GPS</button>
        </div>

        <div class="row3">
          <div><label>Tandan Kecil</label><input type="number" id="kecil" min="0" value="0" /></div>
          <div><label>Tandan Besar</label><input type="number" id="besar" min="0" value="0" /></div>
          <div><label>Janjang</label><input type="number" id="janjang" min="0" value="0" /></div>
        </div>

        <label>Foto Bukti</label>
        <div class="row2">
          <button type="button" id="btnKamera" style="margin:0;background:#1b5e20;color:#fff;">Buka Kamera</button>
          <button type="button" id="btnGaleri" style="margin:0;background:#334155;color:#fff;">Pilih Galeri</button>
        </div>
        <input type="file" id="fotoKamera" accept="image/*" capture="environment" style="display:none;" />
        <input type="file" id="fotoGaleri" accept="image/*" style="display:none;" />
        <img id="preview" alt="Preview" />

        <label>Catatan</label>
        <textarea id="catatan" rows="2" placeholder="Kendala / kondisi buah..."></textarea>

        <button type="submit" class="btn-save" id="btnSubmit">+ Simpan Laporan</button>
        <button type="button" class="btn-cancel" id="btnCancel">Batal Edit</button>
      </form>

      <div class="tools">
        <button type="button" class="btn-share" id="btnShareLatest">Share Foto + Rekap WA</button>
        <button type="button" class="btn-wa" id="btnWa">Salin Rekap WA</button>
        <button type="button" class="btn-pdf" id="btnPrintPdf">Cetak / Simpan PDF</button>
        <button type="button" class="btn-io" id="btnBackup">Backup JSON</button>
        <button type="button" class="btn-io" id="btnRestore">Restore JSON</button>
        <input type="file" id="fileRestore" accept="application/json" style="display:none;" />
      </div>
    </div>

    <div class="rekap" id="rekap"></div>
    <div id="listLaporan"></div>
  </div>
  <div class="toast" id="toast"></div>

  <script>
    const KEY = "rekap_janjangan_tph_v1";
    const LOGO_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 140"><path d="M68 10 C68 10 22 65 22 96 C22 121 43 136 68 136 C93 136 114 121 114 96 C114 65 68 10 68 10 Z" fill="#ea580c"/><path d="M68 128 L68 84 M68 92 C54 80 39 81 31 87 M68 92 C82 80 97 81 105 87 M68 82 C57 65 44 62 35 66 M68 82 C79 65 92 62 101 66" stroke="#ffffff" stroke-width="5" stroke-linecap="round" fill="none"/><text x="134" y="64" font-family="Georgia, serif" font-size="34" font-weight="700" fill="#14532d">Kurnia Sawit</text><text x="134" y="108" font-family="Georgia, serif" font-size="34" font-weight="700" fill="#ea580c">Lestari</text></svg>`.trim();
    const LOGO_DATA_URL = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(LOGO_SVG);

    const toastEl = document.getElementById("toast");
    const showToast = (msg) => {
      toastEl.textContent = msg;
      toastEl.style.display = "block";
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => { toastEl.style.display = "none"; }, 2200);
    };

    const logoWeb = document.getElementById("logoWeb");
    const logoPrint = document.getElementById("logoPrint");
    const printDate = document.getElementById("printDate");
    logoWeb.src = LOGO_DATA_URL;
    logoPrint.src = LOGO_DATA_URL;

    const form = document.getElementById("formTph");
    const tglInput = document.getElementById("tanggal");
    const tphSelect = document.getElementById("tphSelect");
    const wrapManual = document.getElementById("wrapManual");
    const tphManual = document.getElementById("tphManual");
    const lokasiInput = document.getElementById("lokasi");
    const kecilInput = document.getElementById("kecil");
    const besarInput = document.getElementById("besar");
    const janjangInput = document.getElementById("janjang");
    const catatanInput = document.getElementById("catatan");
    const fotoKamera = document.getElementById("fotoKamera");
    const fotoGaleri = document.getElementById("fotoGaleri");
    const preview = document.getElementById("preview");
    const btnSubmit = document.getElementById("btnSubmit");
    const btnCancel = document.getElementById("btnCancel");
    const btnLokasi = document.getElementById("btnLokasi");
    const listEl = document.getElementById("listLaporan");
    const rekapEl = document.getElementById("rekap");

    let fotoBase64 = "";
    let editIndex = null;
    tglInput.value = new Date().toISOString().split("T")[0];

    const loadData = () => JSON.parse(localStorage.getItem(KEY) || "[]");
    const saveData = (arr) => {
      try { localStorage.setItem(KEY, JSON.stringify(arr)); return true; }
      catch { alert("Memori penuh. Backup JSON dulu lalu hapus data lama."); return false; }
    };

    const toggleManual = () => {
      wrapManual.style.display = tphSelect.value === "MANUAL" ? "block" : "none";
      tphManual.required = tphSelect.value === "MANUAL";
    };
    tphSelect.addEventListener("change", toggleManual);

    const getTphValue = () => tphSelect.value === "MANUAL" ? tphManual.value.trim() : tphSelect.value;

    const resetForm = () => {
      form.reset();
      tglInput.value = new Date().toISOString().split("T")[0];
      fotoBase64 = "";
      editIndex = null;
      preview.style.display = "none";
      toggleManual();
      btnSubmit.textContent = "+ Simpan Laporan";
      btnCancel.style.display = "none";
    };
    btnCancel.addEventListener("click", resetForm);

    btnLokasi.addEventListener("click", () => {
      if (!navigator.geolocation) return showToast("GPS tidak didukung, isi manual.");
      btnLokasi.disabled = true;
      btnLokasi.textContent = "Mencari...";
      navigator.geolocation.getCurrentPosition(
        (pos) => {
          lokasiInput.value = `${pos.coords.latitude.toFixed(6)}, ${pos.coords.longitude.toFixed(6)}`;
          btnLokasi.disabled = false;
          btnLokasi.textContent = "Ambil GPS";
          showToast("GPS tersimpan");
        },
        () => {
          btnLokasi.disabled = false;
          btnLokasi.textContent = "Ambil GPS";
          showToast("GPS gagal, isi manual saja.");
        },
        { enableHighAccuracy: false, timeout: 7000, maximumAge: 60000 }
      );
    });

    document.getElementById("btnKamera").addEventListener("click", () => fotoKamera.click());
    document.getElementById("btnGaleri").addEventListener("click", () => fotoGaleri.click());

    const handleFoto = (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          const canvas = document.createElement("canvas");
          const MAX_W = 900;
          const scale = img.width > MAX_W ? MAX_W / img.width : 1;
          canvas.width = img.width * scale;
          canvas.height = img.height * scale;
          canvas.getContext("2d").drawImage(img, 0, 0, canvas.width, canvas.height);
          fotoBase64 = canvas.toDataURL("image/jpeg", 0.7);
          preview.src = fotoBase64;
          preview.style.display = "block";
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    };
    fotoKamera.addEventListener("change", handleFoto);
    fotoGaleri.addEventListener("change", handleFoto);

    const formatCaptionWa = (item) => {
      const lokasi = item.lokasi ? ` ${item.lokasi}` : "";
      const catatan = item.catatan ? ` - ${item.catatan}` : "";
      return `${item.tph}${lokasi} : ${item.janjang} Janjang (kecil ${item.kecil}, Besar ${item.besar}).${catatan}`;
    };

    const buildRekapText = (data) => {
      const k = data.reduce((a, b) => a + b.kecil, 0);
      const b = data.reduce((a, b) => a + b.besar, 0);
      const j = data.reduce((a, b) => a + b.janjang, 0);
      return [
        "Rekap Janjangan TPH - Kurnia Sawit Lestari",
        `Total: ${data.length} titik | kecil ${k}, Besar ${b}, ${j} Janjang`,
        ...data.map(d => formatCaptionWa(d))
      ].join("\n");
    };

    const copyTextFallback = (teks) => {
      if (navigator.clipboard?.writeText) {
        navigator.clipboard.writeText(teks)
          .then(() => showToast("Rekap WA tersalin"))
          .catch(() => prompt("Salin manual:", teks));
      } else {
        prompt("Salin manual:", teks);
      }
    };

    document.getElementById("btnWa").addEventListener("click", () => {
      const data = loadData();
      if (!data.length) return showToast("Belum ada laporan");
      copyTextFallback(buildRekapText(data));
    });

    document.getElementById("btnPrintPdf").addEventListener("click", () => {
      if (!loadData().length) return showToast("Belum ada laporan");
      printDate.textContent = tglInput.value || new Date().toISOString().slice(0, 10);
      window.print();
    });

    window.shareItemWa = async (index = 0) => {
      const data = loadData();
      const item = data[index];
      if (!item) return showToast("Belum ada laporan");
      const caption = formatCaptionWa(item);

      if (!navigator.onLine) {
        copyTextFallback(caption);
        showToast("Offline: teks disalin, kirim saat ada sinyal");
        return;
      }

      if (item.foto && navigator.share) {
        try {
          const blob = await (await fetch(item.foto)).blob();
          const file = new File([blob], `${item.tph}_${item.tanggal}.jpg`, { type: "image/jpeg" });
          if (!navigator.canShare || navigator.canShare({ files: [file] })) {
            await navigator.share({ files: [file], text: caption });
            return;
          }
        } catch (err) {
          if (err?.name === "AbortError") return;
        }
      }
      copyTextFallback(caption);
      window.location.href = `https://wa.me/?text=${encodeURIComponent(caption)}`;
    };

    document.getElementById("btnShareLatest").addEventListener("click", () => window.shareItemWa(0));

    function render() {
      const data = loadData();
      const k = data.reduce((a, b) => a + b.kecil, 0);
      const b = data.reduce((a, b) => a + b.besar, 0);
      const j = data.reduce((a, b) => a + b.janjang, 0);
      rekapEl.innerHTML = `
        <div><small>TITIK</small><br/>${data.length}</div>
        <div><small>Kecil</small><br/>${k}</div>
        <div><small>Besar</small><br/>${b}</div>
        <div><small>Janjang</small><br/>${j}</div>
      `;

      if (!data.length) {
        listEl.innerHTML = `<div class="card meta" style="text-align:center;">Belum ada laporan.</div>`;
        return;
      }

      listEl.innerHTML = data.map((d, i) => `
        <div class="card entry">
          <div style="display:flex;justify-content:space-between;"><strong>${d.tph}</strong><span class="meta">${d.tanggal}</span></div>
          ${d.lokasi ? `<div class="meta">Lokasi: ${d.lokasi}</div>` : ""}
          <div>
            ${d.kecil ? `<span class="badge">${d.kecil} kecil</span>` : ""}
            ${d.besar ? `<span class="badge">${d.besar} besar</span>` : ""}
            ${d.janjang ? `<span class="badge">${d.janjang} janjang</span>` : ""}
          </div>
          ${d.catatan ? `<div class="meta" style="margin-top:6px;">${d.catatan}</div>` : ""}
          ${d.foto ? `<img src="${d.foto}" alt="${d.tph}" />` : ""}
          <div class="actions no-print">
            <button class="btn-share-item" onclick="shareItemWa(${i})">Share WA</button>
            <button class="btn-edit" onclick="editItem(${i})">Edit</button>
            <button class="btn-del" onclick="hapusItem(${i})">Hapus</button>
          </div>
        </div>
      `).join("");
    }

    window.editItem = (i) => {
      const d = loadData()[i];
      if (!d) return;
      editIndex = i;
      tglInput.value = d.tanggal;
      const cocok = Array.from(tphSelect.options).some(o => o.value === d.tph);
      if (cocok) { tphSelect.value = d.tph; tphManual.value = ""; }
      else { tphSelect.value = "MANUAL"; tphManual.value = d.tph; }
      toggleManual();
      lokasiInput.value = d.lokasi || "";
      kecilInput.value = d.kecil;
      besarInput.value = d.besar;
      janjangInput.value = d.janjang;
      catatanInput.value = d.catatan || "";
      fotoBase64 = d.foto || "";
      preview.src = fotoBase64;
      preview.style.display = fotoBase64 ? "block" : "none";
      btnSubmit.textContent = "Update Laporan";
      btnCancel.style.display = "block";
      form.scrollIntoView({ behavior: "smooth" });
    };

    window.hapusItem = (i) => {
      if (!confirm("Hapus laporan ini?")) return;
      const data = loadData();
      data.splice(i, 1);
      saveData(data);
      if (editIndex === i) resetForm();
      render();
      showToast("Laporan dihapus");
    };

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const tphVal = getTphValue();
      if (!tphVal) return showToast("Isi nama TPH dulu");
      const data = loadData();
      const payload = {
        tanggal: tglInput.value,
        tph: tphVal,
        lokasi: lokasiInput.value.trim(),
        kecil: Number(kecilInput.value) || 0,
        besar: Number(besarInput.value) || 0,
        janjang: Number(janjangInput.value) || 0,
        catatan: catatanInput.value.trim(),
        foto: fotoBase64
      };
      if (editIndex !== null) data[editIndex] = payload;
      else data.unshift(payload);
      if (!saveData(data)) return;
      resetForm();
      render();
      showToast("Laporan tersimpan");
    });

    document.getElementById("btnBackup").addEventListener("click", () => {
      const blob = new Blob([localStorage.getItem(KEY) || "[]"], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `backup-rekap-janjangan-tph-${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast("Backup JSON diunduh");
    });

    const fileRestore = document.getElementById("fileRestore");
    document.getElementById("btnRestore").addEventListener("click", () => fileRestore.click());
    fileRestore.addEventListener("change", (e) => {
      const f = e.target.files[0];
      if (!f) return;
      const r = new FileReader();
      r.onload = () => {
        try {
          const parsed = JSON.parse(r.result);
          if (!Array.isArray(parsed)) throw new Error();
          saveData(parsed);
          render();
          showToast("Restore berhasil");
        } catch { showToast("File JSON tidak valid"); }
      };
      r.readAsText(f);
    });

    render();

    if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("sw.js").catch(() => {});
    }
  </script>
</body>
</html>
