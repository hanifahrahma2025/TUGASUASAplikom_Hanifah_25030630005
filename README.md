# Kumpulan Tugas Hanifah Rahma Sari

Berikut adalah kumpulan tugas saya untuk mata kuliah Aplikom.

[Repositori GitHub](https://github.com/hanifahrahma2025/TUGASUASAplikom_Hanifah_25030630005)

<div id="commits">Memuat riwayat commit...</div>
<script>
(function () {
  var repo = "hanifahrahma2025/TUGASUASAplikom_Hanifah_25030630005";
  var box = document.getElementById("commits");
  function el(tag, text, parent) {
    var e = document.createElement(tag);
    if (text) e.textContent = text;
    if (parent) parent.appendChild(e);
    return e;
  }
  fetch("https://api.github.com/repos/" + repo + "/commits?per_page=30")
    .then(function (r) { return r.json(); })
    .then(function (list) {
      box.textContent = "";
      var ol = el("ol", "", box);
      list.forEach(function (c) {
        var li = el("li", "", ol);
        li.style.marginBottom = "10px";
        var a = el("a", c.commit.message.split("\n")[0], li);
        a.href = c.html_url;
        a.target = "_blank";
        var tgl = new Date(c.commit.author.date).toLocaleString("id-ID");
        var small = el("small", " (" + c.sha.substring(0, 7) + " · " + tgl + ")", li);
        small.style.color = "#57606a";
        var det = el("details", "", li);
        el("summary", "Lihat file yang berubah", det);
        det.addEventListener("toggle", function () {
          if (det.dataset.loaded) return;
          det.dataset.loaded = "1";
          fetch(c.url).then(function (r) { return r.json(); }).then(function (d) {
            var ul = el("ul", "", det);
            d.files.forEach(function (f) {
              el("li", f.filename + " (" + f.status + ", +" + f.additions + " / -" + f.deletions + ")", ul);
            });
          }).catch(function () { el("p", "Gagal memuat detail.", det); });
        });
      });
    })
    .catch(function () { box.textContent = "Gagal memuat riwayat commit."; });
})();
</script>
