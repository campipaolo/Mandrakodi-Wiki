<button onclick="estraiMandraKodi()" style="background-color: #3f51b5; color: white; padding: 12px 24px; border: none; border-radius: 4px; font-size: 16px; font-weight: bold; cursor: pointer;">
  📦 Apri ed Estrai MandraKodi.zip
</button>

<div id="risultato-zip" style="margin-top: 20px;"></div>

<script src="https://cloudflare.com"></script>
<script>
async function estraiMandraKodi() {
  const box = document.getElementById('risultato-zip');
  box.innerHTML = '⏳ Lettura ed estrazione dalla Release in corso...';

  const urlRelease = 'https://github.com';
  const proxyUrl = 'https://corsproxy.io' + encodeURIComponent(urlRelease);

  try {
    const response = await fetch(proxyUrl);
    if (!response.ok) throw new Error('HTTP ' + response.status + ' nel recupero del file');
    
    const blob = await response.blob();
    const zip = await JSZip.loadAsync(blob);

    let html = '<h4>Contenuto estratto (clicca su un file per scaricarlo):</h4><ul>';
    
    for (const [nomeFile, fileObj] of Object.entries(zip.files)) {
      if (!fileObj.dir) {
        const contenuto = await fileObj.async('blob');
        const linkDownload = URL.createObjectURL(contenuto);
        html += `<li><a href="${linkDownload}" download="${nomeFile.split('/').pop()}">${nomeFile}</a></li>`;
      }
    }
    html += '</ul>';
    box.innerHTML = html;

  } catch (errore) {
    box.innerHTML = '❌ Errore: ' + errore.message;
  }
}
</script>
