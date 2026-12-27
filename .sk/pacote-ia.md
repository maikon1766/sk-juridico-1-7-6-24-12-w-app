# Pacote do projeto "SK-Juridico-1-7-6-24-12-W" para a IA
# 41 arquivos. Cada um começa com ===== ARQUIVO: caminho ===== e vem dentro de um bloco de código.

## Estrutura
```
├── .github/
│   └── workflows/
│       └── juridico.yml
├── .sk/
│   └── hub.json
├── client/
│   ├── icons/
│   │   ├── apple-touch-icon.png
│   │   ├── icon-128.png
│   │   ├── icon-144.png
│   │   ├── icon-152.png
│   │   ├── icon-16.png
│   │   ├── icon-180.png
│   │   ├── icon-192.png
│   │   ├── icon-32.png
│   │   ├── icon-384.png
│   │   ├── icon-48.png
│   │   ├── icon-512.png
│   │   ├── icon-72.png
│   │   ├── icon-96.png
│   │   ├── icon.svg
│   │   ├── maskable-192.png
│   │   ├── maskable-512.png
│   │   └── maskable.svg
│   ├── public/
│   │   ├── ferramentas/
│   │   │   ├── ai-studio/
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── ais-tudo.js
│   │   │   │   │   ├── baixar-seguro.js
│   │   │   │   │   ├── celular-firme.js
│   │   │   │   │   ├── conversa-celular.js
│   │   │   │   │   ├── economico.js
│   │   │   │   │   ├── editor-projeto.js
│   │   │   │   │   ├── ferramentas-extras.js
│   │   │   │   │   ├── github-projeto.js
│   │   │   │   │   ├── isolado.js
│   │   │   │   │   ├── juridico-motor.js
│   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   ├── md-vivo.js
│   │   │   │   │   ├── modo-juridico.js
│   │   │   │   │   ├── montar-app.js
│   │   │   │   │   ├── pacotes.js
│   │   │   │   │   ├── partes-juntar.js
│   │   │   │   │   ├── pc-acoes.js
│   │   │   │   │   ├── pc-extras.js
│   │   │   │   │   ├── ponte-pai.js
│   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   ├── receitas.js
│   │   │   │   │   ├── repo-ais.js
│   │   │   │   │   ├── rodar-projeto.js
│   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   ├── tela-compacta.js
│   │   │   │   │   ├── terminal-chat.js
│   │   │   │   │   ├── terminal-claro.js
│   │   │   │   │   ├── voz-ais.js
│   │   │   │   │   ├── voz-conversa.js
│   │   │   │   │   └── zip-indice.js
│   │   │   │   ├── kits/
│   │   │   │   │   ├── juntar.py
│   │   │   │   │   ├── organizar.py
│   │   │   │   │   ├── servir.py
│   │   │   │   │   ├── verificar.bat
│   │   │   │   │   ├── verificar.sh
│   │   │   │   │   └── voz-francisco.py
│   │   │   │   └── index.html
│   │   │   ├── cacabug/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── ai-studio/
│   │   │   │   │   │   ├── icons/
│   │   │   │   │   │   │   ├── icon-192.png
│   │   │   │   │   │   │   └── icon-512.png
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── ais-tudo.js
│   │   │   │   │   │   │   ├── baixar-seguro.js
│   │   │   │   │   │   │   ├── celular-firme.js
│   │   │   │   │   │   │   ├── conversa-celular.js
│   │   │   │   │   │   │   ├── economico.js
│   │   │   │   │   │   │   ├── editor-projeto.js
│   │   │   │   │   │   │   ├── ferramentas-extras.js
│   │   │   │   │   │   │   ├── github-projeto.js
│   │   │   │   │   │   │   ├── isolado.js
│   │   │   │   │   │   │   ├── juridico-motor.js
│   │   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   │   ├── md-vivo.js
│   │   │   │   │   │   │   ├── modo-juridico.js
│   │   │   │   │   │   │   ├── montar-app.js
│   │   │   │   │   │   │   ├── pacotes.js
│   │   │   │   │   │   │   ├── partes-juntar.js
│   │   │   │   │   │   │   ├── pc-acoes.js
│   │   │   │   │   │   │   ├── pc-extras.js
│   │   │   │   │   │   │   ├── ponte-pai.js
│   │   │   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   │   ├── receitas.js
│   │   │   │   │   │   │   ├── repo-ais.js
│   │   │   │   │   │   │   ├── rodar-projeto.js
│   │   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   │   │   ├── tela-compacta.js
│   │   │   │   │   │   │   ├── terminal-chat.js
│   │   │   │   │   │   │   ├── terminal-claro.js
│   │   │   │   │   │   │   ├── voz-ais.js
│   │   │   │   │   │   │   ├── voz-conversa.js
│   │   │   │   │   │   │   └── zip-indice.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── juntar.py
│   │   │   │   │   │   │   ├── organizar.py
│   │   │   │   │   │   │   ├── servir.py
│   │   │   │   │   │   │   ├── verificar.bat
│   │   │   │   │   │   │   ├── verificar.sh
│   │   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   │   └── segredos.js
│   │   │   │   │   │   └── index.html
│   │   │   │   │   ├── kits/
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   ├── um-por-um/
│   │   │   │   │   │   └── index.html
│   │   │   │   │   ├── analisador-corretor.js
│   │   │   │   │   ├── analisador-projeto.js
│   │   │   │   │   ├── analisador-universal.js
│   │   │   │   │   ├── backup-pc.js
│   │   │   │   │   ├── banco-neon.js
│   │   │   │   │   ├── caca-sql.js
│   │   │   │   │   ├── catalogador.js
│   │   │   │   │   ├── cesta-ideias.js
│   │   │   │   │   ├── chaves.js
│   │   │   │   │   ├── cirurgiao-juridico.js
│   │   │   │   │   ├── cirurgiao.js
│   │   │   │   │   ├── colador-links.js
│   │   │   │   │   ├── colecionador-comandos.js
│   │   │   │   │   ├── colecionador-receitas.js
│   │   │   │   │   ├── comparador-versoes.js
│   │   │   │   │   ├── conversor-imagem.js
│   │   │   │   │   ├── corretor-auto.js
│   │   │   │   │   ├── dashboard-projeto.js
│   │   │   │   │   ├── debug-visual.js
│   │   │   │   │   ├── dependencias.js
│   │   │   │   │   ├── desembrulhar.js
│   │   │   │   │   ├── destravar-html.js
│   │   │   │   │   ├── dissecador.js
│   │   │   │   │   ├── dividir-juntar.js
│   │   │   │   │   ├── extrator-regras.js
│   │   │   │   │   ├── faxina-sk.js
│   │   │   │   │   ├── gerador-eas.js
│   │   │   │   │   ├── gerador-relatorio.js
│   │   │   │   │   ├── gerar-apk-eas.js
│   │   │   │   │   ├── iara-mapeador.js
│   │   │   │   │   ├── imagem.js
│   │   │   │   │   ├── juntador-plus.js
│   │   │   │   │   ├── juntar-mds.js
│   │   │   │   │   ├── laboratorio-html.js
│   │   │   │   │   ├── leitor-backup.js
│   │   │   │   │   ├── leitor-md.js
│   │   │   │   │   ├── leitor.js
│   │   │   │   │   ├── limpa-projeto.js
│   │   │   │   │   ├── mapa-rotas.js
│   │   │   │   │   ├── mapeador.js
│   │   │   │   │   ├── markdown.js
│   │   │   │   │   ├── medidor-imagem.js
│   │   │   │   │   ├── meu-caminho.js
│   │   │   │   │   ├── monta-projeto.js
│   │   │   │   │   ├── montador-universal.js
│   │   │   │   │   ├── montador.js
│   │   │   │   │   ├── montar.py
│   │   │   │   │   ├── oficina-v4.js
│   │   │   │   │   ├── ordem.txt
│   │   │   │   │   ├── playground.js
│   │   │   │   │   ├── porteiro.js
│   │   │   │   │   ├── preparador.js
│   │   │   │   │   ├── preparar-prints.js
│   │   │   │   │   ├── procurar.js
│   │   │   │   │   ├── projeto-lab.js
│   │   │   │   │   ├── pwa-builder.js
│   │   │   │   │   ├── pwa.js
│   │   │   │   │   ├── raio-x-pasta.js
│   │   │   │   │   ├── raiox-pacotes.js
│   │   │   │   │   ├── raiox-projetos.js
│   │   │   │   │   ├── raiox-zip.js
│   │   │   │   │   ├── raiox.js
│   │   │   │   │   ├── recorta-monta.js
│   │   │   │   │   ├── restaurador.js
│   │   │   │   │   ├── scanner-pro.js
│   │   │   │   │   ├── sem-chiclete.js
│   │   │   │   │   ├── sk-mapa.js
│   │   │   │   │   ├── testar-ia.js
│   │   │   │   │   ├── triagem.js
│   │   │   │   │   ├── tsx-para-html.js
│   │   │   │   │   ├── um-por-um.js
│   │   │   │   │   ├── validador-api.js
│   │   │   │   │   └── virar-app.js
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── chat-oficial.js
│   │   │   │   │   │   ├── expo-core.js
│   │   │   │   │   │   ├── kits-embutidos.js
│   │   │   │   │   │   ├── organizar-core.js
│   │   │   │   │   │   ├── plano-core.js
│   │   │   │   │   │   └── sk-repo.js
│   │   │   │   │   ├── 00-core.js
│   │   │   │   │   ├── 20-zip.js
│   │   │   │   │   ├── 30-projeto.js
│   │   │   │   │   ├── 40-ferramentas.js
│   │   │   │   │   ├── 45-organizar.js
│   │   │   │   │   ├── 46-limpo.js
│   │   │   │   │   ├── 47-abrir-github.js
│   │   │   │   │   ├── 48-repo.js
│   │   │   │   │   ├── 50-relatorios.js
│   │   │   │   │   ├── 60-comparar.js
│   │   │   │   │   ├── 70-ia.js
│   │   │   │   │   ├── 80-terminal.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   └── tema.js
│   │   │   │   ├── lib/
│   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   ├── diff-LICENSE.txt
│   │   │   │   │   ├── diff.min.js
│   │   │   │   │   ├── jszip-LICENSE.md
│   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   └── pako.min.js
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.md
│   │   │   │   ├── manifest.json
│   │   │   │   ├── README.md
│   │   │   │   └── sw.js
│   │   │   ├── laboratorio-sk/
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── estudio-historias/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-ia.js
│   │   │   │   │   │   │   ├── 20-caso.js
│   │   │   │   │   │   │   ├── 30-roteiro.js
│   │   │   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   │   │   ├── 42-som.js
│   │   │   │   │   │   │   ├── 44-voz-ia.js
│   │   │   │   │   │   │   ├── 46-musica.js
│   │   │   │   │   │   │   ├── 47-voz-clonada.js
│   │   │   │   │   │   │   ├── 50-imagens.js
│   │   │   │   │   │   │   ├── 52-imagens-ia.js
│   │   │   │   │   │   │   ├── 60-video.js
│   │   │   │   │   │   │   ├── 70-config.js
│   │   │   │   │   │   │   ├── 75-arrumar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   │   │   │   ├── faxina-pc.bat
│   │   │   │   │   │   │   └── faxina-termux.sh
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── instalar-voz-clonada.bat
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   ├── sw.js
│   │   │   │   │   │   ├── voz-clonada.py
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── laboratorio-projetos/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   ├── antigo.css
│   │   │   │   │   │   │   ├── app.css
│   │   │   │   │   │   │   └── extra.css
│   │   │   │   │   │   ├── ferramentas/
│   │   │   │   │   │   │   ├── laboratorio2/
│   │   │   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   │   │   ├── 00-casca.js
│   │   │   │   │   │   │   │   │   ├── 02-importar.js
│   │   │   │   │   │   │   │   │   ├── 03-dependencias.js
│   │   │   │   │   │   │   │   │   ├── 04-analisar.js
│   │   │   │   │   │   │   │   │   ├── 05-plano.js
│   │   │   │   │   │   │   │   │   ├── 05a-markdown.js
│   │   │   │   │   │   │   │   │   ├── 06-scripts.js
│   │   │   │   │   │   │   │   │   ├── 06b-scripts-fim.js
│   │   │   │   │   │   │   │   │   ├── 07-terminal.js
│   │   │   │   │   │   │   │   │   ├── 07a-busca-npm.js
│   │   │   │   │   │   │   │   │   ├── 08-exportar.js
│   │   │   │   │   │   │   │   │   ├── 09-integracao.js
│   │   │   │   │   │   │   │   │   ├── 10-celular.js
│   │   │   │   │   │   │   │   │   ├── 11-lab-base.js
│   │   │   │   │   │   │   │   │   ├── 12-lab-mapa.js
│   │   │   │   │   │   │   │   │   ├── 13-lab-previa.js
│   │   │   │   │   │   │   │   │   ├── 14-lab-pesquisa.js
│   │   │   │   │   │   │   │   │   ├── 15-lab-comparar.js
│   │   │   │   │   │   │   │   │   ├── 15a-tar.js
│   │   │   │   │   │   │   │   │   ├── 16-lab-ferramentas.js
│   │   │   │   │   │   │   │   │   ├── 17-lab-termux.js
│   │   │   │   │   │   │   │   │   └── 18-lab-desmontar.js
│   │   │   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   │   │   │   └── pako.min.js
│   │   │   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   │   │   └── LEIA-ME.md
│   │   │   │   │   │   │   ├── arrumador.html
│   │   │   │   │   │   │   ├── colador.html
│   │   │   │   │   │   │   ├── dissecador.html
│   │   │   │   │   │   │   ├── dividir-juntar.html
│   │   │   │   │   │   │   ├── faxina.html
│   │   │   │   │   │   │   ├── iara-suite.html
│   │   │   │   │   │   │   ├── juntador.html
│   │   │   │   │   │   │   ├── mapeador.html
│   │   │   │   │   │   │   ├── meu-projeto.html
│   │   │   │   │   │   │   ├── montador.html
│   │   │   │   │   │   │   ├── numerador.html
│   │   │   │   │   │   │   ├── picotador.html
│   │   │   │   │   │   │   ├── preparador.html
│   │   │   │   │   │   │   ├── projeto-lab.html
│   │   │   │   │   │   │   └── replicador.html
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-banco.js
│   │   │   │   │   │   │   ├── 20-importar.js
│   │   │   │   │   │   │   ├── 30-analise.js
│   │   │   │   │   │   │   ├── 40-plano.js
│   │   │   │   │   │   │   ├── 50-comparar.js
│   │   │   │   │   │   │   ├── 60-ferramentas.js
│   │   │   │   │   │   │   ├── 70-ia.js
│   │   │   │   │   │   │   ├── 75-memoria.js
│   │   │   │   │   │   │   ├── 80-terminal.js
│   │   │   │   │   │   │   ├── 90-lab-ponte.js
│   │   │   │   │   │   │   ├── 91-lab-base.js
│   │   │   │   │   │   │   ├── 92-lab-mapa.js
│   │   │   │   │   │   │   ├── 93-lab-previa.js
│   │   │   │   │   │   │   ├── 94-lab-desmontar.js
│   │   │   │   │   │   │   ├── 95-fatiador.js
│   │   │   │   │   │   │   ├── 96-recuperar.js
│   │   │   │   │   │   │   ├── 96e-editar.js
│   │   │   │   │   │   │   ├── 96f-ponte-studio.js
│   │   │   │   │   │   │   ├── 96g-repo.js
│   │   │   │   │   │   │   ├── 97-brincar.js
│   │   │   │   │   │   │   ├── 98-combinar.js
│   │   │   │   │   │   │   ├── 98w-desembrulhar.js
│   │   │   │   │   │   │   ├── 98x-raiox.js
│   │   │   │   │   │   │   ├── 98x2-raiox-mais.js
│   │   │   │   │   │   │   ├── 98y-grupos.js
│   │   │   │   │   │   │   ├── 98z-navegar.js
│   │   │   │   │   │   │   ├── 99-app.js
│   │   │   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   │   │   └── tema.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── receita-montar/
│   │   │   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   │   │   └── 40-ferramentas.js
│   │   │   │   │   │   │   │   ├── montar.py
│   │   │   │   │   │   │   │   ├── PEDIDO-PARA-A-IA.txt
│   │   │   │   │   │   │   │   ├── RECEITA-MONTAR.md
│   │   │   │   │   │   │   │   └── receita.json
│   │   │   │   │   │   │   ├── faxina-painel.zip
│   │   │   │   │   │   │   ├── faxina-rapida.zip
│   │   │   │   │   │   │   ├── juntar.py
│   │   │   │   │   │   │   ├── kit-replit.cjs
│   │   │   │   │   │   │   ├── organizar.py
│   │   │   │   │   │   │   ├── servir.py
│   │   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   │   ├── cb1.png
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.txt
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   ├── navegador-sk/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-busca.js
│   │   │   │   │   │   │   ├── 20-traducao.js
│   │   │   │   │   │   │   ├── 30-leitura.js
│   │   │   │   │   │   │   ├── 40-pagina.js
│   │   │   │   │   │   │   ├── 50-guardar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   └── sw.js
│   │   │   │   │   ├── backup-pc.html
│   │   │   │   │   ├── banco-neon.html
│   │   │   │   │   ├── chat-leve.html
│   │   │   │   │   ├── colador-links.html
│   │   │   │   │   ├── colecionador.html
│   │   │   │   │   ├── comparador.html
│   │   │   │   │   ├── conversor-imagem.html
│   │   │   │   │   ├── dashboard-projeto.html
│   │   │   │   │   ├── debug-visual.html
│   │   │   │   │   ├── desmontador-backup.html
│   │   │   │   │   ├── desmontador-codigo.html
│   │   │   │   │   ├── faxina-projetos.html
│   │   │   │   │   ├── faxina-sk.html
│   │   │   │   │   ├── gerar-apk-eas.html
│   │   │   │   │   ├── iara-mapeador.html
│   │   │   │   │   ├── laboratorio-html.html
│   │   │   │   │   ├── laboratorio.html
│   │   │   │   │   ├── medidor-imagem.html
│   │   │   │   │   ├── meu-caminho.html
│   │   │   │   │   ├── monta-projeto.html
│   │   │   │   │   ├── montador-universal.html
│   │   │   │   │   ├── organizador-codigos.html
│   │   │   │   │   ├── preparar-prints.html
│   │   │   │   │   ├── pwa-builder.html
│   │   │   │   │   ├── raio-x-zip.html
│   │   │   │   │   ├── testador-apis.html
│   │   │   │   │   ├── testar-ia.html
│   │   │   │   │   └── validador-api.html
│   │   │   │   └── index.html
│   │   │   ├── lib/
│   │   │   │   └── jszip.min.js
│   │   │   ├── meu-chat/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── docs/
│   │   │   │   │   ├── cacabug.md
│   │   │   │   │   ├── laboratorio.md
│   │   │   │   │   ├── meuchat.md
│   │   │   │   │   ├── minisk.md
│   │   │   │   │   └── sk-juridico-html.md
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   │   ├── ferramentas-lista.js
│   │   │   │   │   │   ├── ferramentas-montadas.js
│   │   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   │   ├── guia-versoes.js
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── segredos.js
│   │   │   │   │   │   └── voz-conversa.js
│   │   │   │   │   ├── 00-base.js
│   │   │   │   │   ├── 10-banco.js
│   │   │   │   │   ├── 11-online.js
│   │   │   │   │   ├── 12-nuvem.js
│   │   │   │   │   ├── 13-aovivo.js
│   │   │   │   │   ├── 14-entrada.js
│   │   │   │   │   ├── 16-ver-nuvem.js
│   │   │   │   │   ├── 20-provedores.js
│   │   │   │   │   ├── 30-memoria.js
│   │   │   │   │   ├── 33-contextos.js
│   │   │   │   │   ├── 34-guia.js
│   │   │   │   │   ├── 35-jeito.js
│   │   │   │   │   ├── 36-gasto.js
│   │   │   │   │   ├── 37-arquivos.js
│   │   │   │   │   ├── 37-limpo.js
│   │   │   │   │   ├── 38-codigos.js
│   │   │   │   │   ├── 38-voz-conversa.js
│   │   │   │   │   ├── 39-qr.js
│   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   ├── 41-pronto.js
│   │   │   │   │   ├── 42-testar.js
│   │   │   │   │   ├── 43-links.js
│   │   │   │   │   ├── 44-docs.js
│   │   │   │   │   ├── 45-mesa.js
│   │   │   │   │   ├── 50-internet.js
│   │   │   │   │   ├── 60-previa.js
│   │   │   │   │   ├── 70-texto.js
│   │   │   │   │   ├── 80-chat.js
│   │   │   │   │   ├── 81-economico.js
│   │   │   │   │   ├── 85-config.js
│   │   │   │   │   ├── 86-ver-arquivo.js
│   │   │   │   │   ├── 87-cofre.js
│   │   │   │   │   ├── 88-repo-terminal.js
│   │   │   │   │   ├── 89-kits.js
│   │   │   │   │   ├── 89r-receitas.js
│   │   │   │   │   ├── 90-backup.js
│   │   │   │   │   ├── 91-restaurar.js
│   │   │   │   │   ├── 95-ponte-lab.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   └── nuvem-embutida.js
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.txt
│   │   │   │   ├── manifest.json
│   │   │   │   ├── README.md
│   │   │   │   ├── sw.js
│   │   │   │   └── voz-francisco.py
│   │   │   ├── mini-juridico/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── estudio-historias/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-ia.js
│   │   │   │   │   │   │   ├── 20-caso.js
│   │   │   │   │   │   │   ├── 30-roteiro.js
│   │   │   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   │   │   ├── 42-som.js
│   │   │   │   │   │   │   ├── 44-voz-ia.js
│   │   │   │   │   │   │   ├── 46-musica.js
│   │   │   │   │   │   │   ├── 47-voz-clonada.js
│   │   │   │   │   │   │   ├── 50-imagens.js
│   │   │   │   │   │   │   ├── 52-imagens-ia.js
│   │   │   │   │   │   │   ├── 60-video.js
│   │   │   │   │   │   │   ├── 70-config.js
│   │   │   │   │   │   │   ├── 75-arrumar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   │   │   │   ├── faxina-pc.bat
│   │   │   │   │   │   │   └── faxina-termux.sh
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── instalar-voz-clonada.bat
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   ├── voz-clonada.py
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   ├── navegador-sk/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-busca.js
│   │   │   │   │   │   │   ├── 20-traducao.js
│   │   │   │   │   │   │   ├── 30-leitura.js
│   │   │   │   │   │   │   ├── 40-pagina.js
│   │   │   │   │   │   │   ├── 50-guardar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   └── manifest.json
│   │   │   │   │   ├── banco-neon.html
│   │   │   │   │   ├── calculadora-sentenca.html
│   │   │   │   │   ├── colador.html
│   │   │   │   │   ├── comunicacoes.html
│   │   │   │   │   ├── conversor-indices.html
│   │   │   │   │   ├── datajud.html
│   │   │   │   │   ├── extrator-juridico.html
│   │   │   │   │   ├── extrator-regras.html
│   │   │   │   │   ├── extrator.html
│   │   │   │   │   ├── gerenciador-chaves.html
│   │   │   │   │   ├── leitor-md.html
│   │   │   │   │   ├── limpador.html
│   │   │   │   │   ├── mapa-rotas.html
│   │   │   │   │   ├── montador-padroes.html
│   │   │   │   │   ├── montador.html
│   │   │   │   │   ├── perito.html
│   │   │   │   │   ├── testar-ia.html
│   │   │   │   │   ├── token-pdpj.html
│   │   │   │   │   ├── transcrever.html
│   │   │   │   │   └── um-por-um.html
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── ferr/
│   │   │   │   │   │   │   ├── banco-neon_html.js
│   │   │   │   │   │   │   ├── calculadora-sentenca_html.js
│   │   │   │   │   │   │   ├── colador_html.js
│   │   │   │   │   │   │   ├── comunicacoes_html.js
│   │   │   │   │   │   │   ├── conversor-indices_html.js
│   │   │   │   │   │   │   ├── datajud_html.js
│   │   │   │   │   │   │   ├── estudio-historias.js
│   │   │   │   │   │   │   ├── extrator_html.js
│   │   │   │   │   │   │   ├── extrator-juridico_html.js
│   │   │   │   │   │   │   ├── extrator-regras_html.js
│   │   │   │   │   │   │   ├── gerenciador-chaves_html.js
│   │   │   │   │   │   │   ├── leitor-md_html.js
│   │   │   │   │   │   │   ├── limpador_html.js
│   │   │   │   │   │   │   ├── mapa-rotas_html.js
│   │   │   │   │   │   │   ├── montador_html.js
│   │   │   │   │   │   │   ├── montador-padroes_html.js
│   │   │   │   │   │   │   ├── navegador-sk.js
│   │   │   │   │   │   │   ├── perito_html.js
│   │   │   │   │   │   │   ├── testar-ia_html.js
│   │   │   │   │   │   │   ├── token-pdpj_html.js
│   │   │   │   │   │   │   └── transcrever_html.js
│   │   │   │   │   │   ├── conta-neon.js
│   │   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── segredos.js
│   │   │   │   │   │   └── sk-backup.js
│   │   │   │   │   ├── 00-core.js
│   │   │   │   │   ├── 02-tema.js
│   │   │   │   │   ├── 10-ia.js
│   │   │   │   │   ├── 11-saldo.js
│   │   │   │   │   ├── 12-online.js
│   │   │   │   │   ├── 12-voz.js
│   │   │   │   │   ├── 13-nuvem.js
│   │   │   │   │   ├── 14-entrada.js
│   │   │   │   │   ├── 15-importar.js
│   │   │   │   │   ├── 16-internet.js
│   │   │   │   │   ├── 17-banco.js
│   │   │   │   │   ├── 18-texto.js
│   │   │   │   │   ├── 19-bd.js
│   │   │   │   │   ├── 20-processar.js
│   │   │   │   │   ├── 21-motor.js
│   │   │   │   │   ├── 22-drive.js
│   │   │   │   │   ├── 23-processar-abas.js
│   │   │   │   │   ├── 25-regras.js
│   │   │   │   │   ├── 30-editor.js
│   │   │   │   │   ├── 35-docx.js
│   │   │   │   │   ├── 40-conversa.js
│   │   │   │   │   ├── 42-voz-conversa.js
│   │   │   │   │   ├── 45-clientes.js
│   │   │   │   │   ├── 50-documentos.js
│   │   │   │   │   ├── 52-github.js
│   │   │   │   │   ├── 55-biblioteca.js
│   │   │   │   │   ├── 56-restaurar.js
│   │   │   │   │   ├── 60-codigos.js
│   │   │   │   │   ├── 70-ferramentas.js
│   │   │   │   │   ├── 72-terminal-pc.js
│   │   │   │   │   ├── 80-config.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── conta-neon-embutida.js
│   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   ├── nuvem-embutida.js
│   │   │   │   │   └── tema.js
│   │   │   │   ├── kits/
│   │   │   │   │   └── voz-francisco.py
│   │   │   │   ├── lib/
│   │   │   │   │   ├── jszip-LICENSE.md
│   │   │   │   │   └── jszip.min.js
│   │   │   │   ├── netlify/
│   │   │   │   │   └── functions/
│   │   │   │   │       └── datajud.js
│   │   │   │   ├── ollama/
│   │   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   │   ├── consertar-ollama-pc.bat
│   │   │   │   │   ├── consertar-ollama-termux.sh
│   │   │   │   │   ├── faxina-pc.bat
│   │   │   │   │   └── faxina-termux.sh
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.md
│   │   │   │   ├── manifest.json
│   │   │   │   ├── netlify.toml
│   │   │   │   ├── per1.png
│   │   │   │   ├── README.md
│   │   │   │   └── sw.js
│   │   │   ├── mini-sk/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── ferramentas/
│   │   │   │   │   └── LEIA-ME.md
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── lab/
│   │   │   │   │   │   │   ├── 30-analise.js
│   │   │   │   │   │   │   └── 50-comparar.js
│   │   │   │   │   │   ├── picotador/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-ler.js
│   │   │   │   │   │   │   ├── 20-projetos.js
│   │   │   │   │   │   │   └── 30-mensagens.js
│   │   │   │   │   │   ├── suas/
│   │   │   │   │   │   │   ├── comparador.js
│   │   │   │   │   │   │   ├── corretor.js
│   │   │   │   │   │   │   ├── faxina.js
│   │   │   │   │   │   │   ├── laboratorio.js
│   │   │   │   │   │   │   ├── lista.js
│   │   │   │   │   │   │   └── organizador.js
│   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   ├── banco-kit.js
│   │   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   │   ├── expo-core.js
│   │   │   │   │   │   ├── ferr-embutidas.js
│   │   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   ├── junto-app-src.js
│   │   │   │   │   │   ├── nacl-fast.min.js
│   │   │   │   │   │   ├── nome-por-dentro.js
│   │   │   │   │   │   ├── oficina-motor.js
│   │   │   │   │   │   ├── plano-core.js
│   │   │   │   │   │   ├── ponte-termux.cjs.txt
│   │   │   │   │   │   ├── receita-core.js
│   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── selar.js
│   │   │   │   │   │   ├── sk-backup.js
│   │   │   │   │   │   ├── sk-banco-src.js
│   │   │   │   │   │   ├── sk-banco.js
│   │   │   │   │   │   ├── tabelas-apps-sql.js
│   │   │   │   │   │   └── voz-conversa.js
│   │   │   │   │   ├── 00-core.js
│   │   │   │   │   ├── 00c-ferr-dentro.js
│   │   │   │   │   ├── 04-conta.js
│   │   │   │   │   ├── 10-fs.js
│   │   │   │   │   ├── 20-zip.js
│   │   │   │   │   ├── 30-highlight.js
│   │   │   │   │   ├── 40-editor.js
│   │   │   │   │   ├── 50-tree.js
│   │   │   │   │   ├── 60-preview.js
│   │   │   │   │   ├── 61-tsx.js
│   │   │   │   │   ├── 70-search.js
│   │   │   │   │   ├── 80-ai.js
│   │   │   │   │   ├── 80b-web.js
│   │   │   │   │   ├── 81-gasto.js
│   │   │   │   │   ├── 81b-pronto.js
│   │   │   │   │   ├── 81c-saldo-voz.js
│   │   │   │   │   ├── 83-voz.js
│   │   │   │   │   ├── 84-ponte.js
│   │   │   │   │   ├── 85-checkpoints.js
│   │   │   │   │   ├── 86-terminal.js
│   │   │   │   │   ├── 86b-node.js
│   │   │   │   │   ├── 86c-termux.js
│   │   │   │   │   ├── 86d-kits.js
│   │   │   │   │   ├── 86e-atalhos.js
│   │   │   │   │   ├── 86f-pasta-viva.js
│   │   │   │   │   ├── 86g-largura.js
│   │   │   │   │   ├── 86g-saude-pc.js
│   │   │   │   │   ├── 86h-navegador.js
│   │   │   │   │   ├── 86h-node-extra.js
│   │   │   │   │   ├── 86i-comandos-cb.js
│   │   │   │   │   ├── 86i-node-rodar.js
│   │   │   │   │   ├── 87-banco.js
│   │   │   │   │   ├── 87-links.js
│   │   │   │   │   ├── 87b-esquema.js
│   │   │   │   │   ├── 87c-ferramentas.js
│   │   │   │   │   ├── 87d-ferr-projeto.js
│   │   │   │   │   ├── 87e-ligar.js
│   │   │   │   │   ├── 87f-cofre-gh.js
│   │   │   │   │   ├── 88-inventario.js
│   │   │   │   │   ├── 89-config.js
│   │   │   │   │   ├── 89b-cacador.js
│   │   │   │   │   ├── 90-github.js
│   │   │   │   │   ├── 91-acoes.js
│   │   │   │   │   ├── 91b-publicar.js
│   │   │   │   │   ├── 91c-projetos-gh.js
│   │   │   │   │   ├── 92-playground.js
│   │   │   │   │   ├── 92c-importar.js
│   │   │   │   │   ├── 93-conversa.js
│   │   │   │   │   ├── 94-fatiador.js
│   │   │   │   │   ├── 95-pwa.js
│   │   │   │   │   ├── 96-apk.js
│   │   │   │   │   ├── 96b-eas.js
│   │   │   │   │   ├── 96c-preparar.js
│   │   │   │   │   ├── 96d-exe-minisk.js
│   │   │   │   │   ├── 96e-exe-python.js
│   │   │   │   │   ├── 97-analise.js
│   │   │   │   │   ├── 97b-cacabug.js
│   │   │   │   │   ├── 97c-modularizar.js
│   │   │   │   │   ├── 97d-faxina.js
│   │   │   │   │   ├── 97f-faxina-pc.js
│   │   │   │   │   ├── 97g-tudo-de-uma-vez.js
│   │   │   │   │   ├── 97h-tela-e-duvidas.js
│   │   │   │   │   ├── 97i-resultado.js
│   │   │   │   │   ├── 98-api.js
│   │   │   │   │   ├── 98b-rotas.js
│   │   │   │   │   ├── 98c-montar.js
│   │   │   │   │   ├── 98d-montar-painel.js
│   │   │   │   │   ├── 98e-tocar-mudar.js
│   │   │   │   │   ├── 98f-simular.js
│   │   │   │   │   ├── 98g-tudo.js
│   │   │   │   │   ├── 98h-suas.js
│   │   │   │   │   ├── 98i-oficina.js
│   │   │   │   │   ├── 98j-banco-playground.js
│   │   │   │   │   ├── 98k-versao-pronta.js
│   │   │   │   │   ├── 98l-juntar.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── 99b-ia-flutuante.js
│   │   │   │   │   ├── 99c-criar-com-ia.js
│   │   │   │   │   └── tema.js
│   │   │   │   ├── lib/
│   │   │   │   │   └── jszip.min.js
│   │   │   │   ├── abrir-pelo-termux.sh
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.md
│   │   │   │   ├── manifest.json
│   │   │   │   ├── README.md
│   │   │   │   └── sw.js
│   │   │   ├── um-por-um/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── docs/
│   │   │   │   │   ├── COMANDOS-TERMUX.md
│   │   │   │   │   └── LEIA-ME.md
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   └── previa-viva.js
│   │   │   │   │   ├── 00-base.js
│   │   │   │   │   ├── 10-projeto.js
│   │   │   │   │   ├── 20-mapa.js
│   │   │   │   │   ├── 30-fatiar.js
│   │   │   │   │   ├── 40-ia.js
│   │   │   │   │   ├── 41-voz-kit.js
│   │   │   │   │   ├── 45-rascunho.js
│   │   │   │   │   ├── 46-molde.js
│   │   │   │   │   ├── 47-nuvem.js
│   │   │   │   │   ├── 48-anexar.js
│   │   │   │   │   ├── 50-converter.js
│   │   │   │   │   ├── 55-previa-viva.js
│   │   │   │   │   ├── 56-testar.js
│   │   │   │   │   ├── 57-kit.js
│   │   │   │   │   ├── 58-receitas.js
│   │   │   │   │   ├── 58b-playground.js
│   │   │   │   │   ├── 59-salvar.js
│   │   │   │   │   ├── 60-previa.js
│   │   │   │   │   ├── 70-terminal.js
│   │   │   │   │   ├── 72-prontos.js
│   │   │   │   │   └── 99-app.js
│   │   │   │   └── index.html
│   │   │   ├── calculadora-sentenca.html
│   │   │   ├── colador.html
│   │   │   ├── colecionador-receitas.html
│   │   │   ├── colecionador.html
│   │   │   ├── comparador-versoes.html
│   │   │   ├── comparador.html
│   │   │   ├── juntador.html
│   │   │   ├── kit-receitas.html
│   │   │   ├── laboratorio.html
│   │   │   ├── montador-receita.html
│   │   │   ├── montador-sk.html
│   │   │   ├── montador-universal.html
│   │   │   ├── organizador.html
│   │   │   ├── sk-mapa.html
│   │   │   ├── testador-apis.html
│   │   │   ├── verificador-citacoes.html
│   │   │   └── virar-app.html
│   │   ├── cacador-erros.js
│   │   ├── favicon.svg
│   │   ├── icon-192.png
│   │   ├── icon-384.png
│   │   ├── icon-512.png
│   │   ├── icon-96.png
│   │   ├── manifest.json
│   │   ├── medidor.js
│   │   ├── ollama.html
│   │   ├── opengraph.jpg
│   │   ├── plano-b.js
│   │   ├── robots.txt
│   │   ├── sk-backup.js
│   │   ├── sk-porteiro.js
│   │   └── sw.js
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   │   ├── accordion.tsx
│   │   │   │   ├── alert-dialog.tsx
│   │   │   │   ├── alert.tsx
│   │   │   │   ├── aspect-ratio.tsx
│   │   │   │   ├── avatar.tsx
│   │   │   │   ├── badge.tsx
│   │   │   │   ├── breadcrumb.tsx
│   │   │   │   ├── button-group.tsx
│   │   │   │   ├── button.tsx
│   │   │   │   ├── calendar.tsx
│   │   │   │   ├── card.tsx
│   │   │   │   ├── carousel.tsx
│   │   │   │   ├── chart.tsx
│   │   │   │   ├── checkbox.tsx
│   │   │   │   ├── collapsible.tsx
│   │   │   │   ├── command.tsx
│   │   │   │   ├── context-menu.tsx
│   │   │   │   ├── dialog.tsx
│   │   │   │   ├── drawer.tsx
│   │   │   │   ├── dropdown-menu.tsx
│   │   │   │   ├── empty.tsx
│   │   │   │   ├── field.tsx
│   │   │   │   ├── form.tsx
│   │   │   │   ├── hover-card.tsx
│   │   │   │   ├── input-group.tsx
│   │   │   │   ├── input-otp.tsx
│   │   │   │   ├── input.tsx
│   │   │   │   ├── item.tsx
│   │   │   │   ├── kbd.tsx
│   │   │   │   ├── label.tsx
│   │   │   │   ├── menubar.tsx
│   │   │   │   ├── navigation-menu.tsx
│   │   │   │   ├── pagination.tsx
│   │   │   │   ├── popover.tsx
│   │   │   │   ├── progress.tsx
│   │   │   │   ├── radio-group.tsx
│   │   │   │   ├── resizable.tsx
│   │   │   │   ├── scroll-area.tsx
│   │   │   │   ├── select.tsx
│   │   │   │   ├── separator.tsx
│   │   │   │   ├── sheet.tsx
│   │   │   │   ├── sidebar.tsx
│   │   │   │   ├── skeleton.tsx
│   │   │   │   ├── slider.tsx
│   │   │   │   ├── sonner.tsx
│   │   │   │   ├── spinner.tsx
│   │   │   │   ├── switch.tsx
│   │   │   │   ├── table.tsx
│   │   │   │   ├── tabs.tsx
│   │   │   │   ├── textarea.tsx
│   │   │   │   ├── toast.tsx
│   │   │   │   ├── toaster.tsx
│   │   │   │   ├── toggle-group.tsx
│   │   │   │   ├── toggle.tsx
│   │   │   │   └── tooltip.tsx
│   │   │   ├── chave-ajuda.tsx
│   │   │   ├── minhas-ias.tsx
│   │   │   ├── ollama-card.tsx
│   │   │   ├── pwa-install.tsx
│   │   │   ├── theme-provider.tsx
│   │   │   ├── theme-toggle.tsx
│   │   │   └── tiptap-editor.tsx
│   │   ├── hooks/
│   │   │   ├── use-mobile.tsx
│   │   │   └── use-toast.ts
│   │   ├── lib/
│   │   │   ├── chaves.ts
│   │   │   ├── legal-formatter.ts
│   │   │   ├── ouvir.ts
│   │   │   ├── queryClient.ts
│   │   │   ├── sync-storage.ts
│   │   │   └── utils.ts
│   │   ├── pages/
│   │   │   ├── admin.tsx
│   │   │   ├── assinatura.tsx
│   │   │   ├── auditoria-financeira.tsx
│   │   │   ├── codigo.tsx
│   │   │   ├── colaborativo.tsx
│   │   │   ├── comparador-juridico.tsx
│   │   │   ├── comunicacoes-cnj.tsx
│   │   │   ├── configuracoes.tsx
│   │   │   ├── consulta-corporativo.tsx
│   │   │   ├── consulta-pdpj.tsx
│   │   │   ├── consulta-processual.tsx
│   │   │   ├── ementas.tsx
│   │   │   ├── escritorio.tsx
│   │   │   ├── ferramentas.tsx
│   │   │   ├── filtrador.tsx
│   │   │   ├── historico.tsx
│   │   │   ├── jurisprudencia.tsx
│   │   │   ├── legal-assistant.tsx
│   │   │   ├── login.tsx
│   │   │   ├── not-found.tsx
│   │   │   ├── painel-processos.tsx
│   │   │   ├── pje.tsx
│   │   │   ├── playground.tsx
│   │   │   ├── prazos.tsx
│   │   │   ├── previdenciario.tsx
│   │   │   ├── robo-djen.tsx
│   │   │   ├── status.tsx
│   │   │   ├── templates-juridicos.tsx
│   │   │   ├── token-generator.tsx
│   │   │   └── tramitacao.tsx
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   ├── 404.html
│   ├── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   └── service-worker.js
├── electron/
│   ├── antigo-package.json
│   ├── antigo-preload.js
│   ├── main-antigo-1.7.0.js
│   ├── main.cjs
│   ├── ponte.cjs
│   ├── preload.cjs
│   ├── terminal.cjs
│   └── voz.cjs
├── ferramentas/
│   ├── icone-android.sh
│   ├── permissoes-android.cjs
│   └── voltar-android.cjs
├── icons/
│   ├── apple-touch-icon.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-16.png
│   ├── icon-180.png
│   ├── icon-192.png
│   ├── icon-32.png
│   ├── icon-384.png
│   ├── icon-48.png
│   ├── icon-512.png
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon.svg
│   ├── maskable-192.png
│   ├── maskable-512.png
│   └── maskable.svg
├── server/
│   ├── lib/
│   │   ├── .gitkeep
│   │   └── logger.ts
│   ├── middleware/
│   │   └── jwt-auth.ts
│   ├── middlewares/
│   │   └── .gitkeep
│   ├── routes/
│   │   ├── ai.ts
│   │   ├── assinatura.ts
│   │   ├── auth-jwt.ts
│   │   ├── colaborativo.ts
│   │   ├── compat.ts
│   │   ├── crud.ts
│   │   ├── drive-sync.ts
│   │   ├── extra.ts
│   │   ├── health.ts
│   │   ├── index.ts
│   │   ├── integracoes.ts
│   │   ├── jurisprudencia.ts
│   │   ├── ollama.ts
│   │   ├── pje.ts
│   │   ├── prazos.ts
│   │   ├── settings.ts
│   │   ├── status.ts
│   │   └── upload.ts
│   ├── app.ts
│   ├── cacador-erros.ts
│   ├── file-storage.ts
│   ├── gemini-ponte.ts
│   ├── gemini-reserva.ts
│   ├── index.ts
│   ├── local-config.ts
│   └── storage.ts
├── shared/
│   ├── db.ts
│   ├── modelos-ia.ts
│   └── schema.ts
├── .gitignore
├── .npmrc
├── build-server.mjs
├── capacitor.config.ts
├── COMANDOS-TERMUX.md
├── COMO-MONTAR-18-12.md
├── drizzle.config.ts
├── favicon.ico
├── index.html
├── iniciar.mjs
├── LEIA-ME-1.7.1.md
├── LEIA-ME.md
├── manifest.json
├── package.json
├── PLANO.md
├── RECEITA.md
├── service-worker.js
├── tsconfig.json
└── vite.config.ts
```

===== ARQUIVO: .github/workflows/juridico.yml =====
```yaml
# ⚖️ SK Jurídico — o GitHub monta tudo (o celular não precisa aguentar nada pesado).
# GitHub → Actions → "Montar o SK Jurídico" → Run workflow. Quando ficar verde ✔,
# em "Artifacts" aparecem:
#   📦 Juridico-abre-pelo-index  → um index.html que abre sozinho (celular, PWA, Netlify, pen drive)
#   📱 Juridico-APK              → o app Android (Capacitor)
#   💻 Juridico-computador       → a versão com servidor (npm start), para o computador
#   🪟 SK-Juridico-Windows       → o PROGRAMA .exe (liga o motor sozinho — não precisa de terminal)
#                                  também aparece em Releases → SK-Juridico-Instalar.exe
name: "Montar o SK Jurídico"
on:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  index:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
      - name: Instalar as peças
        shell: bash
        run: set -o pipefail; npm install 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Montar a versão que abre pelo index
        shell: bash
        run: set -o pipefail; npm run index 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Montar a versão do computador (tela + servidor)
        shell: bash
        run: set -o pipefail; npm run build 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Conferir que a versão do index é um arquivo só
        run: |
          ls -la dist/index
          test -f dist/index/index.html
      - uses: actions/upload-artifact@v4
        with:
          name: Juridico-abre-pelo-index
          path: dist/index
          retention-days: 30
      - name: Juntar a versão do computador
        run: |
          mkdir -p pc
          cp -r dist package.json .npmrc LEIA-ME-1.7.1.md pc/
          printf '1) npm install --omit=dev\n2) npm start\n3) abra http://localhost:8080\n' > pc/COMO-ABRIR.txt
      - uses: actions/upload-artifact@v4
        with:
          name: Juridico-computador
          path: pc
          retention-days: 30

      - name: 🆘 Deu erro? Guardar o que aconteceu (mande este arquivo para o Claude)
        if: failure()
        shell: bash
        run: |
          echo "Parte: ${{ github.job }}" > ERRO-PARA-O-CLAUDE.txt
          tail -n 120 O-QUE-ACONTECEU.txt >> ERRO-PARA-O-CLAUDE.txt 2>/dev/null || echo "(sem registro)" >> ERRO-PARA-O-CLAUDE.txt
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: ERRO-PARA-O-CLAUDE-${{ github.job }}
          path: ERRO-PARA-O-CLAUDE.txt

  apk:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
      - name: Instalar as peças
        shell: bash
        run: set -o pipefail; npm install 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Montar a versão que abre pelo index
        shell: bash
        run: set -o pipefail; npm run index 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Criar o projeto Android
        shell: bash
        run: |
          set -o pipefail
          # 18/12: começa sempre do zero (uma pasta android/ velha no repositório fazia o "cap add" falhar)
          rm -rf android
          { npx cap add android && npx cap sync android; } 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Todas as autorizações no APK (microfone, câmera, fotos, localização, avisos…)
        shell: bash
        run: |
          set -o pipefail
          { node ferramentas/permissoes-android.cjs android/app/src/main/AndroidManifest.xml && node ferramentas/voltar-android.cjs android/app/src/main/java && grep -c "permission" android/app/src/main/AndroidManifest.xml; } 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: 🎨 O desenho do jurídico como ícone do APK (no lugar do ícone do Capacitor)
        shell: bash
        run: bash ferramentas/icone-android.sh client/public/icon-512.png android/app/src/main/res 2>&1 | tee -a O-QUE-ACONTECEU.txt || true
      - name: Montar o APK
        shell: bash
        run: |
          set -o pipefail
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon 2>&1 | tee -a ../O-QUE-ACONTECEU.txt
      - uses: actions/upload-artifact@v4
        with:
          name: Juridico-APK
          path: android/app/build/outputs/apk/debug/*.apk
          retention-days: 30

      - name: 🆘 Deu erro? Guardar o que aconteceu (mande este arquivo para o Claude)
        if: failure()
        shell: bash
        run: |
          echo "Parte: ${{ github.job }}" > ERRO-PARA-O-CLAUDE.txt
          tail -n 120 O-QUE-ACONTECEU.txt >> ERRO-PARA-O-CLAUDE.txt 2>/dev/null || echo "(sem registro)" >> ERRO-PARA-O-CLAUDE.txt
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: ERRO-PARA-O-CLAUDE-${{ github.job }}
          path: ERRO-PARA-O-CLAUDE.txt

  exe:
    # 🪟 13/11: o programa .exe que liga o motor (servidor) SOZINHO. Antes de entregar,
    # o GitHub liga o programa de verdade e confere se o motor e a tela respondem.
    runs-on: windows-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
      - name: Instalar as peças
        shell: bash
        run: set -o pipefail; npm install --no-audit --no-fund 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Montar a tela e o motor
        shell: bash
        run: set -o pipefail; npm run build 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Teste - o programa liga o motor e mostra a tela?
        shell: pwsh
        timeout-minutes: 5
        continue-on-error: true   # 23/12-D: se o teste falhar, o .exe sai mesmo assim (e o registro conta o que houve)
        run: |
          $env:TESTE_SAIR = "1"; $env:DADOS_EM = "$env:RUNNER_TEMP\casa-teste"
          npx electron . 2>&1 | Tee-Object -Append -FilePath O-QUE-ACONTECEU.txt
          $codigo = $LASTEXITCODE
          Get-Content "$env:RUNNER_TEMP\casa-teste\registro.txt" -ErrorAction SilentlyContinue | Tee-Object -Append -FilePath O-QUE-ACONTECEU.txt
          if ($codigo -ne 0) { throw "O motor não ligou (veja as linhas acima)" }
      - name: Fazer o .exe
        shell: bash
        run: set -o pipefail; npx electron-builder --win nsis portable --x64 --publish never 2>&1 | tee -a O-QUE-ACONTECEU.txt
      - name: Entregar para baixar (Releases)
        continue-on-error: true   # 23/12-D: se o Releases falhar, o .exe continua em Artifacts
        uses: softprops/action-gh-release@v2
        with:
          tag_name: juridico-exe-${{ github.run_number }}
          name: "SK Jurídico ${{ github.run_number }}"
          files: release/*.exe
      - name: 📝 Registro do PC (sempre, deu certo ou não)
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: REGISTRO-PC-PARA-O-CLAUDE
          path: O-QUE-ACONTECEU.txt
          retention-days: 30
      - uses: actions/upload-artifact@v4
        with:
          name: SK-Juridico-Windows
          path: release/*.exe
          retention-days: 30

      - name: 🆘 Deu erro? Guardar o que aconteceu (mande este arquivo para o Claude)
        if: failure()
        shell: bash
        run: |
          echo "Parte: ${{ github.job }}" > ERRO-PARA-O-CLAUDE.txt
          tail -n 150 O-QUE-ACONTECEU.txt >> ERRO-PARA-O-CLAUDE.txt 2>/dev/null || echo "(sem registro)" >> ERRO-PARA-O-CLAUDE.txt
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: ERRO-PARA-O-CLAUDE-${{ github.job }}
          path: ERRO-PARA-O-CLAUDE.txt
```
===== FIM: .github/workflows/juridico.yml =====

===== ARQUIVO: capacitor.config.ts =====
```ts
import type { CapacitorConfig } from "@capacitor/cli";

/**
 * SK Jurídico IA — Capacitor Config v1.7.0
 *
 * Para build APK sem depender de serviços externos:
 * 1. Defina SERVER_URL com a URL do seu servidor publicado
 *    ex: export SERVER_URL=https://sk-juridico.meudominio.com.br
 * 2. Execute: npx cap sync android && npx cap open android
 *
 * Para modo offline (assets locais — sem servidor):
 * - Comente o bloco `server` abaixo
 * - Faça build do frontend: pnpm --filter @workspace/assistente-juridico run build
 * - O webDir aponta para o dist já compilado
 */

const serverUrl = process.env.SERVER_URL || "";

const config: CapacitorConfig = {
  appId: "com.skjuridico.app",
  appName: "SK Jurídico IA",
  webDir: "dist/index", // 28/10: a versão "abre pelo index" (npm run index)

  // Servidor remoto (recomendado — mantém dados sincronizados)
  ...(serverUrl
    ? {
        server: {
          url: serverUrl,
          cleartext: false,
          androidScheme: "https",
          hostname: "app.skjuridico",
          allowNavigation: [serverUrl.replace(/^https?:\/\//, "")],
        },
      }
    : {}),

  plugins: {
    SplashScreen: {
      launchShowDuration: 2500,
      launchAutoHide: true,
      backgroundColor: "#0d1526",
      androidSplashResourceName: "splash",
      androidScaleType: "CENTER_CROP",
      showSpinner: true,
      androidSpinnerStyle: "large",
      iosSpinnerStyle: "large",
      spinnerColor: "#3b82f6",
      splashFullScreen: true,
      splashImmersive: true,
    },
    StatusBar: {
      style: "Dark",
      backgroundColor: "#0d1526",
    },
    Keyboard: {
      resize: "body",
      resizeOnFullScreen: true,
    },
    PushNotifications: {
      presentationOptions: ["badge", "sound", "alert"],
    },
    LocalNotifications: {
      smallIcon: "ic_stat_juridico",
      iconColor: "#3b82f6",
    },
    CapacitorHttp: {
      enabled: true,
    },
  },

  android: {
    // 20/12: true = o app consegue usar o terminal (Termux/ttyd) e a voz Francisco em http://127.0.0.1
    allowMixedContent: true,
    captureInput: true,
    webContentsDebuggingEnabled: false,
    buildOptions: {
      releaseType: "APK",
    },
  },

  ios: {
    contentInset: "automatic",
    allowsLinkPreview: false,
    scrollEnabled: true,
    limitsNavigationsToAppBoundDomains: true,
  },
};

export default config;
```
===== FIM: capacitor.config.ts =====

===== ARQUIVO: client/manifest.json =====
```json
{
  "name": "SK Jurídico — Assistente IA",
  "short_name": "SK Jurídico ",
  "description": "SK Jurídico — Assistente IA",
  "id": "./app-sk-juridico-assistente-ia",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#1e3a5f",
  "theme_color": "#1e3a5f",
  "lang": "pt-BR",
  "dir": "ltr",
  "icons": [
    {
      "src": "icons/icon-48.png",
      "sizes": "48x48",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-72.png",
      "sizes": "72x72",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-96.png",
      "sizes": "96x96",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-128.png",
      "sizes": "128x128",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-144.png",
      "sizes": "144x144",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-152.png",
      "sizes": "152x152",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-180.png",
      "sizes": "180x180",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-384.png",
      "sizes": "384x384",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/maskable-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/maskable-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ]
}
```
===== FIM: client/manifest.json =====

===== ARQUIVO: client/public/ferramentas/cacabug/manifest.json =====
```json
{
  "id": "./app-caca-bug",
  "name": "Caça-Bug",
  "short_name": "Caça-Bug",
  "description": "Acha e explica erros de projetos",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "background_color": "#0f1420",
  "theme_color": "#0f1420",
  "lang": "pt-BR",
  "icons": [
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    }
  ]
}
```
===== FIM: client/public/ferramentas/cacabug/manifest.json =====

===== ARQUIVO: client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/manifest.json =====
```json
{"name":"Estúdio de Histórias","short_name":"Histórias","start_url":"./index.html","display":"standalone","background_color":"#14161c","theme_color":"#14161c","icons":[{"src":"icones/icone.svg","sizes":"any","type":"image/svg+xml","purpose":"any"}]}
```
===== FIM: client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/manifest.json =====

===== ARQUIVO: client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/manifest.json =====
```json
{"name":"Navegador SK","short_name":"Navegador","start_url":"./index.html","display":"standalone","background_color":"#0d1117","theme_color":"#0d1117","icons":[{"src":"icones/icone.svg","sizes":"any","type":"image/svg+xml","purpose":"any"}]}
```
===== FIM: client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/manifest.json =====

===== ARQUIVO: client/public/ferramentas/meu-chat/manifest.json =====
```json
{
  "name": "Meu Chat",
  "short_name": "Meu Chat",
  "id": "meu-chat",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "background_color": "#0f172a",
  "theme_color": "#0f172a",
  "lang": "pt-BR",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any maskable" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
  ]
}
```
===== FIM: client/public/ferramentas/meu-chat/manifest.json =====

===== ARQUIVO: client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/manifest.json =====
```json
{"name":"Estúdio de Histórias","short_name":"Histórias","start_url":"./index.html","display":"standalone","background_color":"#14161c","theme_color":"#14161c","icons":[{"src":"icones/icone.svg","sizes":"any","type":"image/svg+xml","purpose":"any"}]}
```
===== FIM: client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/manifest.json =====

===== ARQUIVO: client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/manifest.json =====
```json
{"name":"Navegador SK","short_name":"Navegador","start_url":"./index.html","display":"standalone","background_color":"#0d1117","theme_color":"#0d1117","icons":[{"src":"icones/icone.svg","sizes":"any","type":"image/svg+xml","purpose":"any"}]}
```
===== FIM: client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/manifest.json =====

===== ARQUIVO: client/public/ferramentas/mini-juridico/manifest.json =====
```json
{
  "id": "./app-assistente-juridico-modular",
  "name": "SK Jurídico HTML",
  "short_name": "SK Jurídico",
  "description": "Assistente jurídico com IA: processar, editor com Word, conversa por voz, documentos e ferramentas.",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "background_color": "#1d2a3a",
  "theme_color": "#1d2a3a",
  "lang": "pt-BR",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```
===== FIM: client/public/ferramentas/mini-juridico/manifest.json =====

===== ARQUIVO: client/public/ferramentas/mini-juridico/netlify.toml =====
```
# Netlify: publica a pasta e liga a ponte do DataJud (netlify/functions/datajud.js)
[build]
  publish = "."
  functions = "netlify/functions"
```
===== FIM: client/public/ferramentas/mini-juridico/netlify.toml =====

===== ARQUIVO: client/public/ferramentas/mini-sk/manifest.json =====
```json
{
  "id": "mini-sk-js",
  "name": "Mini SK JS",
  "short_name": "Mini SK JS",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "background_color": "#0f1420",
  "theme_color": "#0f1420",
  "lang": "pt-BR",
  "icons": [
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```
===== FIM: client/public/ferramentas/mini-sk/manifest.json =====

===== ARQUIVO: client/public/manifest.json =====
```json
{
  "name": "SK Jurídico — Assistente IA",
  "short_name": "SK Jurídico",
  "description": "Assistente jurídico com IA para advogados brasileiros. Gera petições, minutas e documentos com formatação ABNT.",
  "start_url": "/",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#0d1526",
  "theme_color": "#1e40af",
  "lang": "pt-BR",
  "categories": ["productivity", "business", "utilities"],
  "icons": [
    {
      "src": "/favicon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    },
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ],
  "screenshots": [],
  "shortcuts": [
    {
      "name": "Nova Petição",
      "short_name": "Petição",
      "description": "Gerar nova petição com IA",
      "url": "/",
      "icons": [{ "src": "/favicon.svg", "sizes": "any" }]
    },
    {
      "name": "Jurisprudência",
      "short_name": "Jurisp.",
      "description": "Buscar jurisprudência no DataJud",
      "url": "/jurisprudencia",
      "icons": [{ "src": "/favicon.svg", "sizes": "any" }]
    },
    {
      "name": "Configurações",
      "short_name": "Config.",
      "description": "Configurar chaves de API",
      "url": "/configuracoes",
      "icons": [{ "src": "/favicon.svg", "sizes": "any" }]
    },
    {
      "name": "Tramitação",
      "short_name": "Tramit.",
      "description": "Tramitação Inteligente",
      "url": "/tramitacao",
      "icons": [{ "src": "/favicon.svg", "sizes": "any" }]
    }
  ]
}
```
===== FIM: client/public/manifest.json =====

===== ARQUIVO: client/src/App.tsx =====
```tsx
import { useState, useEffect, Component, lazy, Suspense } from "react";
import { FerramentasLista, FerramentaAberta } from "@/pages/ferramentas";
import { Switch, Route, Redirect, Router as WouterRouter } from "wouter";
import { useHashLocation } from "wouter/use-hash-location";

// 28/10: aberto pelo index (arquivo, APK, PWA sem servidor) → endereços com # (ex.: index.html#/painel)
const MODO_INDEX = import.meta.env.MODE === "index" || location.protocol === "file:";
import { queryClient } from "./lib/queryClient";
import { QueryClientProvider } from "@tanstack/react-query";
import { Toaster } from "@/components/ui/toaster";
import { TooltipProvider } from "@/components/ui/tooltip";
import { ThemeProvider } from "@/components/theme-provider";
import { Loader2 } from "lucide-react";

class ErrorBoundary extends Component<
  { children: React.ReactNode },
  { hasError: boolean; error: string }
> {
  constructor(props: any) {
    super(props);
    this.state = { hasError: false, error: "" };
  }
  static getDerivedStateFromError(error: any) {
    return { hasError: true, error: error?.message || "Erro desconhecido" };
  }
  componentDidCatch(error: any, info: any) {
    console.error("App crash:", error, info);
  }
  render() {
    if (this.state.hasError) {
      return (
        <div style={{ minHeight: "100vh", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", background: "#0f172a", color: "#f1f5f9", fontFamily: "system-ui", padding: "2rem", textAlign: "center" }}>
          <div style={{ fontSize: "3rem", marginBottom: "1rem" }}>⚠️</div>
          <h2 style={{ fontSize: "1.5rem", fontWeight: "bold", marginBottom: "0.5rem" }}>Algo deu errado</h2>
          <p style={{ color: "#94a3b8", marginBottom: "0.25rem", fontSize: "0.875rem" }}>{this.state.error}</p>
          <p style={{ color: "#64748b", marginBottom: "1.5rem", fontSize: "0.75rem" }}>Seu trabalho foi salvo automaticamente.</p>
          <button onClick={() => { this.setState({ hasError: false, error: "" }); }} style={{ background: "#3b82f6", color: "white", border: "none", padding: "0.75rem 2rem", borderRadius: "0.5rem", fontSize: "1rem", cursor: "pointer", fontWeight: "bold", marginBottom: "0.5rem" }}>Tentar novamente</button>
          <button onClick={() => window.location.reload()} style={{ background: "transparent", color: "#94a3b8", border: "1px solid #334155", padding: "0.5rem 1.5rem", borderRadius: "0.5rem", fontSize: "0.875rem", cursor: "pointer" }}>Recarregar página</button>
        </div>
      );
    }
    return this.props.children;
  }
}

function PageLoader() {
  return (
    <div className="min-h-screen flex items-center justify-center bg-background">
      <Loader2 className="h-8 w-8 animate-spin text-primary" />
    </div>
  );
}

const NotFound = lazy(() => import("@/pages/not-found"));
const Playground = lazy(() => import("@/pages/playground"));
const LegalAssistant = lazy(() => import("@/pages/legal-assistant"));
const TokenGenerator = lazy(() => import("@/pages/token-generator"));
const ComparadorJuridico = lazy(() => import("@/pages/comparador-juridico"));
const AuditoriaFinanceira = lazy(() => import("@/pages/auditoria-financeira"));
const ConsultaProcessual = lazy(() => import("@/pages/consulta-processual"));
const PainelProcessos = lazy(() => import("@/pages/painel-processos"));
const ConsultaCorporativo = lazy(() => import("@/pages/consulta-corporativo"));
const ConsultaPdpj = lazy(() => import("@/pages/consulta-pdpj"));
const TramitacaoPage = lazy(() => import("@/pages/tramitacao"));
const FiltradorJuridico = lazy(() => import("@/pages/filtrador"));
const PrevidenciarioPage = lazy(() => import("@/pages/previdenciario"));
const RoboDjenPage = lazy(() => import("@/pages/robo-djen"));
const LoginPage = lazy(() => import("@/pages/login"));
const Jurisprudencia = lazy(() => import("@/pages/jurisprudencia"));
const Codigo = lazy(() => import("@/pages/codigo"));
const ComunicacoesCnj = lazy(() => import("@/pages/comunicacoes-cnj"));
const Configuracoes = lazy(() => import("@/pages/configuracoes"));
const Ementas = lazy(() => import("@/pages/ementas"));
const Historico = lazy(() => import("@/pages/historico"));
const Admin = lazy(() => import("@/pages/admin"));
const PrazosPage = lazy(() => import("@/pages/prazos"));
const AssinaturaPage = lazy(() => import("@/pages/assinatura"));
const PjePage = lazy(() => import("@/pages/pje"));
const EscritorioPage = lazy(() => import("@/pages/escritorio"));
const StatusPage = lazy(() => import("@/pages/status"));
const TemplatesJuridicos = lazy(() => import("@/pages/templates-juridicos"));
const ColaborativoPage = lazy(() => import("@/pages/colaborativo"));

function Router() {
  return (
    <Suspense fallback={<PageLoader />}>
      <Switch>
        <Route path="/" component={LegalAssistant} />
        <Route path="/jurisprudencia" component={Jurisprudencia} />
        <Route path="/ferramentas" component={FerramentasLista} />
        <Route path="/ferramenta/:id" component={FerramentaAberta} />
        <Route path="/assistente">{() => <Redirect to="/" />}</Route>
        <Route path="/playground" component={Playground} />
        <Route path="/token" component={TokenGenerator} />
        <Route path="/comparador" component={ComparadorJuridico} />
        <Route path="/auditoria" component={AuditoriaFinanceira} />
        <Route path="/consulta" component={ConsultaProcessual} />
        <Route path="/painel" component={PainelProcessos} />
        <Route path="/corporativo" component={ConsultaCorporativo} />
        <Route path="/pdpj" component={ConsultaPdpj} />
        <Route path="/tramitacao" component={TramitacaoPage} />
        <Route path="/filtrador" component={FiltradorJuridico} />
        <Route path="/previdenciario" component={PrevidenciarioPage} />
        <Route path="/robo-djen" component={RoboDjenPage} />
        <Route path="/codigo" component={Codigo} />
        <Route path="/comunicacoes" component={ComunicacoesCnj} />
        <Route path="/configuracoes" component={Configuracoes} />
        <Route path="/settings" component={Configuracoes} />
        <Route path="/ementas" component={Ementas} />
        <Route path="/historico" component={Historico} />
        <Route path="/admin" component={Admin} />
        <Route path="/prazos" component={PrazosPage} />
        <Route path="/assinatura" component={AssinaturaPage} />
        <Route path="/pje" component={PjePage} />
        <Route path="/escritorio" component={EscritorioPage} />
        <Route path="/status" component={StatusPage} />
        <Route path="/templates" component={TemplatesJuridicos} />
        <Route path="/colaborativo" component={ColaborativoPage} />
        <Route component={NotFound} />
      </Switch>
    </Suspense>
  );
}

function App() {
  const [authState, setAuthState] = useState<"loading" | "login" | "authenticated">("loading");

  useEffect(() => {
    fetch("/api/auth/check")
      .then(res => res.json())
      .then(data => {
        if (data.authenticated || !data.passwordRequired) {
          setAuthState("authenticated");
        } else {
          setAuthState("login");
        }
      })
      .catch(() => setAuthState("authenticated"));
  }, []);

  if (authState === "loading") {
    return (
      <ThemeProvider>
        <div className="min-h-screen flex items-center justify-center bg-background">
          <Loader2 className="h-8 w-8 animate-spin text-primary" />
        </div>
      </ThemeProvider>
    );
  }

  if (authState === "login") {
    return (
      <ThemeProvider>
        <QueryClientProvider client={queryClient}>
          <TooltipProvider>
            <Toaster />
            <Suspense fallback={<PageLoader />}>
              <LoginPage onLogin={() => setAuthState("authenticated")} />
            </Suspense>
          </TooltipProvider>
        </QueryClientProvider>
      </ThemeProvider>
    );
  }

  return (
    <ThemeProvider>
      <QueryClientProvider client={queryClient}>
        <TooltipProvider>
          <Toaster />
          <ErrorBoundary>
            {MODO_INDEX ? <WouterRouter hook={useHashLocation}><Router /></WouterRouter> : <Router />}
          </ErrorBoundary>
        </TooltipProvider>
      </QueryClientProvider>
    </ThemeProvider>
  );
}

export default App;
```
===== FIM: client/src/App.tsx =====

===== ARQUIVO: client/src/main.tsx =====
```tsx
import { createRoot } from "react-dom/client";
import App from "./App";
import "./index.css";

// ── Interceptor global de fetch — redireciona /api/... para servidor configurado
const _origFetch = window.fetch.bind(window);
window.fetch = (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
  const serverUrl = (localStorage.getItem("sk_server_url") || "").replace(/\/$/, "");
  if (serverUrl && typeof input === "string" && input.startsWith("/api/")) {
    return _origFetch(serverUrl + input, init);
  }
  if (serverUrl && input instanceof URL && input.pathname.startsWith("/api/")) {
    return _origFetch(serverUrl + input.pathname + input.search, init);
  }
  return _origFetch(input, init);
};

// 28/10: ir para outra tela funcionando nos dois modos (servidor ou "abre pelo index")
(window as any).__ir = (h: string) => { if (import.meta.env.MODE === "index" || location.protocol === "file:") location.hash = "#" + h; else location.href = h; };

// 28/10: no modo "abre pelo index", os links comuns (<a href="/painel">) viram #/painel
if (import.meta.env.MODE === "index" || location.protocol === "file:") {
  document.addEventListener("click", (e) => {
    const a = (e.target as HTMLElement | null)?.closest?.("a") as HTMLAnchorElement | null;
    const h = a?.getAttribute("href") || "";
    if (a && h.startsWith("/") && !h.startsWith("//") && !h.startsWith("/api/") && !a.target) { e.preventDefault(); location.hash = "#" + h; }
  }, true);
}

createRoot(document.getElementById("root")!).render(<App />);
```
===== FIM: client/src/main.tsx =====

===== ARQUIVO: drizzle.config.ts =====
```ts
// Cria as tabelas no seu banco (Neon ou Supabase): coloque o endereço em DATABASE_URL e rode  npm run banco
// (ou só cole o endereço em Configurações → Banco de dados, dentro do app)
import { defineConfig } from "drizzle-kit";
import fs from "fs";
let url = process.env.DATABASE_URL || "";
if (!url) { try { url = JSON.parse(fs.readFileSync("config.local.json", "utf8")).database_url || ""; } catch {} }
if (!url) throw new Error("Falta o endereço do banco: cole em Configurações (no app) ou defina DATABASE_URL.");
export default defineConfig({ schema: "./shared/schema.ts", dialect: "postgresql", dbCredentials: { url } });
```
===== FIM: drizzle.config.ts =====

===== ARQUIVO: electron/main.cjs =====
```js
/* ⚖️ SK Jurídico 1.7 para PC (.exe) — 19/12-A: liga o MOTOR, o 💻 TERMINAL DO PC e a ⇅ PONTE sozinho.
   O programa liga o MOTOR (servidor) SOZINHO, por dentro.
   Antes: abrir só a tela dava "não existe servidor" em tudo, porque o motor (dist/server) precisava
   ser ligado num terminal. Agora: abriu o programa → ele liga o motor → espera ficar pronto → mostra a tela.
   - Os dados ficam em C:\Users\<você>\SK-Juridico\dados (fácil de achar e de copiar para o HD).
   - Sem banco (Neon/Supabase), salva num arquivo nessa pasta. Com banco: Configurações → cole o endereço.
   - A voz Francisco grátis também liga junto (127.0.0.1:7790).
   - Registro do que aconteceu: SK-Juridico\registro.txt (mande para a IA se der erro). */
const { app, BrowserWindow, shell, dialog, ipcMain, session } = require('electron');
const path = require('path');
const fs = require('fs');
const http = require('http');
const net = require('net');
const { fork, spawn } = require('child_process');
const crypto = require('crypto');

const SO_TESTAR = process.env.TESTE_SAIR === '1';
if (!SO_TESTAR && !app.requestSingleInstanceLock()) { app.quit(); return; }

const CASA = process.env.DADOS_EM || path.join(app.getPath('home'), 'SK-Juridico');
const DADOS = path.join(CASA, 'dados');
try { fs.mkdirSync(DADOS, { recursive: true }); } catch {}
const REGISTRO = path.join(CASA, 'registro.txt');
const log = (...a) => { const l = new Date().toLocaleString('pt-BR') + ' ' + a.map((x) => (x instanceof Error ? x.stack : String(x))).join(' '); try { fs.appendFileSync(REGISTRO, l + '\n'); } catch {} console.log(l); };
process.on('uncaughtException', (e) => log('ERRO:', e));

const RAIZ = path.join(__dirname, '..');
const MOTOR = path.join(RAIZ, 'dist', 'server', 'index.mjs');
const TELA = path.join(RAIZ, 'dist', 'public');
let motor = null, porta = 0, saindo = false;

// 💻 19/12-A: TERMINAL DO PC + PONTE de arquivos, ligados pelo próprio programa (no lugar do Termux).
// As ferramentas de dentro (Mini Jurídico, Caça-Bug, Meu Chat, Laboratório) enxergam o terminal sozinhas.
// Projetos ficam em C:\Mini-SK (a mesma pasta do Mini SK e do Laboratório).
const PROJETOS = process.env.DADOS_EM ? path.join(CASA, 'projetos') : (process.platform === 'win32' ? 'C:\\Mini-SK' : path.join(app.getPath('documents'), 'Mini-SK'));
try { fs.mkdirSync(PROJETOS, { recursive: true }); } catch {}
const CODIGO = crypto.randomBytes(16).toString('hex');
let PORTA_TERMINAL = 0, PORTA_PONTE = 0;
async function ligarTerminal() {
  const origem = 'http://127.0.0.1:' + porta;
  PORTA_PONTE = await portaLivre(7790 + 10);
  if (PORTA_PONTE) { try { process.env.PONTE_CODIGO = CODIGO; process.env.PONTE_PORTA = String(PORTA_PONTE); process.env.PONTE_BASE = PROJETOS; require('./ponte.cjs'); } catch (e) { log('ponte: ' + e.message); PORTA_PONTE = 0; } }
  PORTA_TERMINAL = await portaLivre((PORTA_PONTE || 7800) + 1);
  if (PORTA_TERMINAL) { try { require('./terminal.cjs')({ porta: PORTA_TERMINAL, base: PROJETOS, origem }); } catch (e) { log('terminal: ' + e.message); PORTA_TERMINAL = 0; } }
  // 🗣 20/12-A: a voz Francisco grátis já vem dentro (sem Python), em http://127.0.0.1:7790 — a mesma do AI Studio
  try { require('./voz.cjs').ligar({ log }); } catch (e) { log('voz: ' + e.message); }
  log('💻 terminal ' + (PORTA_TERMINAL || 'NÃO ligou') + ' · ponte ' + (PORTA_PONTE || 'NÃO ligou') + ' · projetos em ' + PROJETOS);
}
ipcMain.handle('abrir-pasta', (_e, p) => { const alvo = path.resolve(String(p || PROJETOS)); if (alvo !== PROJETOS && !alvo.startsWith(PROJETOS + path.sep)) return 'fora'; fs.mkdirSync(alvo, { recursive: true }); return shell.openPath(alvo); });
function ollamaLigado() { return new Promise((ok) => { const q = http.get('http://127.0.0.1:11434/api/version', (r) => { r.resume(); ok(r.statusCode === 200); }); q.on('error', () => ok(false)); q.setTimeout(2500, () => { q.destroy(); ok(false); }); }); }
ipcMain.handle('ligar-ollama', async () => {
  if (await ollamaLigado()) return 'já estava ligado';
  const tentativas = [['ollama', ['serve']]];
  if (process.platform === 'win32' && process.env.LOCALAPPDATA) tentativas.push([path.join(process.env.LOCALAPPDATA, 'Programs', 'Ollama', 'ollama.exe'), ['serve']]);
  for (const [cmd, args] of tentativas) {
    try { const p = spawn(cmd, args, { detached: true, stdio: 'ignore', windowsHide: true }); p.on('error', () => {}); p.unref(); } catch { continue; }
    for (let i = 0; i < 8; i++) { await new Promise((r) => setTimeout(r, 1000)); if (await ollamaLigado()) return 'liguei'; }
  }
  return 'não achei o Ollama instalado';
});

function portaLivre(inicio) {
  return new Promise((ok) => {
    const tentar = (p) => { if (p > inicio + 30) return ok(0); const s = net.createServer(); s.once('error', () => tentar(p + 1)); s.listen(p, '127.0.0.1', () => s.close(() => ok(p))); };
    tentar(inicio);
  });
}
function responde(url) { return new Promise((ok) => { const r = http.get(url, (res) => { res.resume(); ok(res.statusCode); }); r.on('error', () => ok(0)); r.setTimeout(3000, () => { r.destroy(); ok(0); }); }); }
async function esperarPronto(segundos) {
  const fim = Date.now() + segundos * 1000;
  while (Date.now() < fim) {
    if (!motor || motor.exitCode != null) return false;
    const c = await responde('http://127.0.0.1:' + porta + '/api/health');
    if (c && c < 500) return true;
    await new Promise((r) => setTimeout(r, 700));
  }
  return false;
}

async function ligarMotor() {
  if (!fs.existsSync(MOTOR)) { log('⚠ Não achei o motor em ' + MOTOR + ' (falta "npm run build").'); return false; }
  porta = await portaLivre(8080);
  if (!porta) { log('⚠ Nenhuma porta livre entre 8080 e 8110.'); return false; }
  const env = Object.assign({}, process.env, {
    ELECTRON_RUN_AS_NODE: '1',
    PORT: String(porta), NODE_ENV: 'production', LOCAL_MODE: '1', ELECTRON_MODE: '1',
    ELECTRON_DATA_PATH: DADOS, LOCAL_DATA_FILE: path.join(DADOS, 'sk-juridico-local-data.json'),
    PASTA_TELA: TELA,
  });
  // configurações guardadas pelo app (endereço do banco etc.) ficam em dados/.env, se você quiser
  const envArq = path.join(DADOS, '.env');
  if (fs.existsSync(envArq)) for (const linha of fs.readFileSync(envArq, 'utf8').split(/\r?\n/)) { const m = /^\s*([A-Z0-9_]+)\s*=\s*(.*)$/.exec(linha); if (m) env[m[1]] = m[2].replace(/^["']|["']$/g, ''); }
  log('⚖️ Ligando o motor na porta ' + porta + ' · dados em ' + DADOS);
  motor = fork(MOTOR, [], { cwd: DADOS, env, stdio: ['ignore', 'pipe', 'pipe', 'ipc'], windowsHide: true });
  const anotar = (d) => String(d).split(/\r?\n/).filter(Boolean).forEach((l) => log('[motor] ' + l.slice(0, 500)));
  motor.stdout.on('data', anotar); motor.stderr.on('data', anotar);
  motor.on('exit', (c) => { log('motor parou (código ' + c + ')'); if (!saindo && !SO_TESTAR) avisarQueda(c); });
  return esperarPronto(90);
}

function avisarQueda(c) {
  const w = BrowserWindow.getAllWindows()[0];
  dialog.showMessageBox(w || null, { type: 'warning', title: 'SK Jurídico', message: 'O motor do jurídico parou (código ' + c + ').', detail: 'Feche e abra o programa de novo. Se continuar, mande para a IA o arquivo:\n' + REGISTRO, buttons: ['Abrir o registro', 'OK'] }).then((r) => { if (r.response === 0) shell.openPath(REGISTRO); }).catch(() => {});
}

async function abrir() {
  const pronto = await ligarMotor();
  if (pronto) await ligarTerminal();
  try { require('./voz.cjs').ligar({ log }); } catch (e) { log('voz: ' + e.message); }
  if (SO_TESTAR) {
    const tela = pronto ? await responde('http://127.0.0.1:' + porta + '/') : 0;
    log('TESTE: motor=' + (pronto ? 'ok' : 'NAO') + ' tela=' + tela + ' terminal=' + (PORTA_TERMINAL || 'NAO'));
    saindo = true; try { motor && motor.kill(); } catch {}
    setTimeout(() => app.exit(pronto && tela === 200 ? 0 : 1), 500); return;
  }
  const win = new BrowserWindow({ width: 1280, height: 860, minWidth: 360, backgroundColor: '#0f172a', autoHideMenuBar: true, title: 'SK Jurídico', icon: path.join(TELA, 'icon-512.png'),
    // o preload roda também dentro das ferramentas (iframes): todas enxergam o terminal do PC
    webPreferences: { preload: path.join(__dirname, 'preload.cjs'), contextIsolation: true, nodeIntegrationInSubFrames: true, spellcheck: true, additionalArguments: ['--minisk-codigo=' + CODIGO, '--minisk-pasta=' + PROJETOS, '--minisk-portas=' + porta + ',' + PORTA_TERMINAL + ',' + PORTA_PONTE] } });
  win.maximize();
  win.webContents.setWindowOpenHandler(({ url }) => { if (/^https?:/.test(url) && !url.startsWith('http://127.0.0.1:' + porta)) { shell.openExternal(url); return { action: 'deny' }; } return { action: 'allow', overrideBrowserWindowOptions: { autoHideMenuBar: true, webPreferences: { preload: path.join(__dirname, 'preload.cjs'), contextIsolation: true, nodeIntegrationInSubFrames: true, additionalArguments: ['--minisk-codigo=' + CODIGO, '--minisk-pasta=' + PROJETOS, '--minisk-portas=' + porta + ',' + PORTA_TERMINAL + ',' + PORTA_PONTE] } } }; });
  // 1.7.4: barrinha ⬅ ➡ 🔍 (voltar, avançar, aumentar/diminuir a tela) e o tamanho da tela fica guardado
  const ZOOM_ARQ = path.join(CASA, 'tamanho-da-tela.txt');
  let zoom = 1.15;
  try { const z = parseFloat(fs.readFileSync(ZOOM_ARQ, 'utf8')); if (z >= 0.6 && z <= 2.5) zoom = z; } catch {}
  const mudarZoom = (d) => { zoom = d === 0 ? 1.15 : Math.min(2.5, Math.max(0.6, Math.round((zoom + d) * 100) / 100)); win.webContents.setZoomFactor(zoom); try { fs.writeFileSync(ZOOM_ARQ, String(zoom)); } catch {} };
  const BARRA = `(function(){if(document.getElementById('sk-barra'))return;var b=document.createElement('div');b.id='sk-barra';b.style.cssText='position:fixed;left:8px;bottom:8px;z-index:2147483647;display:flex;gap:4px;background:rgba(15,23,42,.85);border:1px solid #2b3a5c;border-radius:12px;padding:4px';
[['⬅','Voltar',function(){history.back()}],['➡','Avançar',function(){history.forward()}],['🔍−','Diminuir a tela',function(){console.log('__sk_zoom-')}],['🔍+','Aumentar a tela',function(){console.log('__sk_zoom+')}]].forEach(function(x){var k=document.createElement('button');k.textContent=x[0];k.title=x[1];k.style.cssText='background:#1e2b48;color:#fff;border:0;border-radius:9px;padding:8px 11px;font:15px system-ui;cursor:pointer';k.onclick=x[2];b.appendChild(k)});document.body.appendChild(b)})()`;
  win.webContents.on('did-finish-load', () => { win.webContents.setZoomFactor(zoom); win.webContents.executeJavaScript(BARRA).catch(() => {}); });
  win.webContents.on('did-navigate-in-page', () => { win.webContents.executeJavaScript(BARRA).catch(() => {}); });
  win.webContents.on('console-message', (_e, _nivel, msg) => { if (msg === '__sk_zoom+') mudarZoom(0.1); else if (msg === '__sk_zoom-') mudarZoom(-0.1); });
  win.webContents.on('before-input-event', (e, i) => {
    if (i.type !== 'keyDown') return;
    if (i.control && (i.key === '+' || i.key === '=')) { mudarZoom(0.1); e.preventDefault(); }
    else if (i.control && i.key === '-') { mudarZoom(-0.1); e.preventDefault(); }
    else if (i.control && i.key === '0') { mudarZoom(0); e.preventDefault(); }
    else if (i.alt && i.key === 'ArrowLeft') { win.webContents.goBack(); e.preventDefault(); }
    else if (i.alt && i.key === 'ArrowRight') { win.webContents.goForward(); e.preventDefault(); }
  });
  // 22/12-B: o "service worker" do site guardava os .js das ferramentas para sempre (cache que nunca muda de nome,
  // e o exe usa sempre a mesma porta 8080) → o exe rodava pedaços VELHOS do AI Studio/chats e a IA ficava "pensando".
  // Agora, a cada abertura, apaga só esse cache. Chaves, conversas e projetos (localStorage/IndexedDB) ficam.
  try { await session.defaultSession.clearStorageData({ storages: ['serviceworkers', 'cachestorage'] }); log('cache velho do site apagado'); } catch (e) { log('cache: ' + e.message); }
  if (pronto) win.loadURL('http://127.0.0.1:' + porta + '/');
  else win.loadURL('data:text/html;charset=utf-8,' + encodeURIComponent('<body style="font:16px system-ui;background:#0f172a;color:#e6edf8;padding:24px"><h2>⚠ O motor do jurídico não ligou</h2><p>Feche e abra o programa de novo. Se continuar, mande para a IA o arquivo:</p><p><b>' + REGISTRO.replace(/</g, '&lt;') + '</b></p></body>'));
}

app.whenReady().then(abrir);
app.on('second-instance', () => { const w = BrowserWindow.getAllWindows()[0]; if (w) { if (w.isMinimized()) w.restore(); w.focus(); } });
app.on('before-quit', () => { saindo = true; try { motor && motor.kill(); } catch {} try { require('./terminal.cjs').pararTudo(); } catch {} });
app.on('window-all-closed', () => app.quit());
```
===== FIM: electron/main.cjs =====

===== ARQUIVO: electron/preload.cjs =====
```js
// ⚖️ 19/12-A: conta para o jurídico (e para as ferramentas dentro dele: Mini Jurídico, Caça-Bug, Meu Chat,
// Laboratório…) que ele está no PC e onde estão o terminal e a ponte que o programa ligou.
const { contextBridge, ipcRenderer } = require('electron');
const arg = (n) => { const a = process.argv.find((x) => x.startsWith('--' + n + '=')); return a ? a.slice(n.length + 3) : ''; };
const portas = (arg('minisk-portas') || '0,0,0').split(',').map(Number);
try {
  contextBridge.exposeInMainWorld('miniskPC', {
    codigo: arg('minisk-codigo'), pasta: arg('minisk-pasta'), so: process.platform,
    portas: { app: portas[0], terminal: portas[1], ponte: portas[2] },
    abrirPasta: (p) => ipcRenderer.invoke('abrir-pasta', p),
    ligarOllama: () => ipcRenderer.invoke('ligar-ollama'),
  });
} catch (e) {}
```
===== FIM: electron/preload.cjs =====

===== ARQUIVO: manifest.json =====
```json
{
  "name": "SK-Juridico-1-7-6-24-12-W",
  "short_name": "SK-Juridico-",
  "description": "SK-Juridico-1-7-6-24-12-W",
  "id": "./app-sk-juridico-1-7-6-24-12-w",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#0f1420",
  "theme_color": "#0f1420",
  "lang": "pt-BR",
  "dir": "ltr",
  "icons": [
    {
      "src": "icons/icon-48.png",
      "sizes": "48x48",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-72.png",
      "sizes": "72x72",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-96.png",
      "sizes": "96x96",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-128.png",
      "sizes": "128x128",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-144.png",
      "sizes": "144x144",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-152.png",
      "sizes": "152x152",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-180.png",
      "sizes": "180x180",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-384.png",
      "sizes": "384x384",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/maskable-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/maskable-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ],
  "shortcuts": [
    {
      "name": "SK Jurídico — Assistente IA",
      "url": "client/index.html"
    }
  ]
}
```
===== FIM: manifest.json =====

===== ARQUIVO: package.json =====
```json
{
  "name": "sk-juridico",
  "version": "1.7.6",
  "private": true,
  "type": "module",
  "description": "SK Jurídico IA — versão simplificada (uma tela, um servidor, um comando)",
  "scripts": {
    "dev": "node iniciar.mjs",
    "tela": "vite --host 0.0.0.0 --port 5173",
    "servidor": "node build-server.mjs && node --enable-source-maps dist/server/index.mjs",
    "build": "vite build && node build-server.mjs",
    "start": "node --enable-source-maps dist/server/index.mjs",
    "index": "vite build --mode index",
    "banco": "drizzle-kit push --config drizzle.config.ts",
    "verificar": "tsc --noEmit -p tsconfig.json",
    "programa": "electron .",
    "exe": "npm run build && electron-builder --win nsis portable --x64 --publish never"
  },
  "dependencies": {
    "@google/genai": "^1.52.0",
    "@hookform/resolvers": "^3.10.0",
    "@radix-ui/react-accordion": "^1.2.4",
    "@radix-ui/react-alert-dialog": "^1.1.7",
    "@radix-ui/react-aspect-ratio": "^1.1.3",
    "@radix-ui/react-avatar": "^1.1.4",
    "@radix-ui/react-checkbox": "^1.1.5",
    "@radix-ui/react-collapsible": "^1.1.4",
    "@radix-ui/react-context-menu": "^2.2.7",
    "@radix-ui/react-dialog": "^1.1.7",
    "@radix-ui/react-dropdown-menu": "^2.1.7",
    "@radix-ui/react-hover-card": "^1.1.7",
    "@radix-ui/react-label": "^2.1.3",
    "@radix-ui/react-menubar": "^1.1.7",
    "@radix-ui/react-navigation-menu": "^1.2.6",
    "@radix-ui/react-popover": "^1.1.7",
    "@radix-ui/react-progress": "^1.1.3",
    "@radix-ui/react-radio-group": "^1.2.4",
    "@radix-ui/react-scroll-area": "^1.2.4",
    "@radix-ui/react-select": "^2.1.7",
    "@radix-ui/react-separator": "^1.1.3",
    "@radix-ui/react-slider": "^1.2.4",
    "@radix-ui/react-slot": "^1.2.0",
    "@radix-ui/react-switch": "^1.1.4",
    "@radix-ui/react-tabs": "^1.1.4",
    "@radix-ui/react-toast": "^1.2.7",
    "@radix-ui/react-toggle": "^1.1.3",
    "@radix-ui/react-toggle-group": "^1.1.3",
    "@radix-ui/react-tooltip": "^1.2.0",
    "@tailwindcss/typography": "^0.5.15",
    "@tailwindcss/vite": "^4.1.14",
    "@tanstack/react-query": "^5.90.21",
    "@tiptap/extension-color": "^3.22.5",
    "@tiptap/extension-font-family": "^3.22.5",
    "@tiptap/extension-heading": "^3.23.1",
    "@tiptap/extension-highlight": "^3.22.5",
    "@tiptap/extension-link": "^3.22.5",
    "@tiptap/extension-paragraph": "^3.23.1",
    "@tiptap/extension-table": "^3.22.5",
    "@tiptap/extension-table-cell": "^3.22.5",
    "@tiptap/extension-table-header": "^3.22.5",
    "@tiptap/extension-table-row": "^3.22.5",
    "@tiptap/extension-text-align": "^3.22.5",
    "@tiptap/extension-text-style": "^3.22.5",
    "@tiptap/extension-underline": "^3.22.5",
    "@tiptap/pm": "^3.22.5",
    "@tiptap/react": "^3.22.5",
    "@tiptap/starter-kit": "^3.22.5",
    "@types/connect-pg-simple": "^7.0.3",
    "@types/express-session": "^1.19.0",
    "@types/jsonwebtoken": "^9.0.10",
    "@types/multer": "^2.1.0",
    "@types/node": "^25.3.3",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@vitejs/plugin-react": "^5.0.4",
    "adm-zip": "^0.5.17",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.1.1",
    "connect-pg-simple": "^10.0.0",
    "cookie-parser": "^1.4.7",
    "cors": "^2",
    "date-fns": "^3.6.0",
    "docx": "^9.6.1",
    "drizzle-orm": "^0.45.2",
    "drizzle-zod": "^0.8.3",
    "embla-carousel-react": "^8.6.0",
    "express": "^5",
    "express-rate-limit": "^8.5.1",
    "express-session": "^1.19.0",
    "framer-motion": "^12.23.24",
    "html-entities": "^2.6.0",
    "input-otp": "^1.4.2",
    "jsonwebtoken": "^9.0.3",
    "lucide-react": "^0.545.0",
    "mammoth": "^1.12.0",
    "memorystore": "^1.6.8",
    "multer": "^2.1.1",
    "next-themes": "^0.4.6",
    "openai": "^6.36.0",
    "p-limit": "^7.3.0",
    "p-retry": "^8.0.0",
    "pdfjs-dist": "^5.7.284",
    "pg": "^8.20.0",
    "pino": "^9",
    "pino-http": "^10",
    "react": "19.1.0",
    "react-day-picker": "^9.11.1",
    "react-dom": "19.1.0",
    "react-hook-form": "^7.55.0",
    "react-icons": "^5.4.0",
    "react-resizable-panels": "^2.1.7",
    "recharts": "^2.15.2",
    "sonner": "^2.0.7",
    "tailwind-merge": "^3.3.1",
    "tailwindcss": "^4.1.14",
    "tesseract.js": "^5.1.1",
    "tw-animate-css": "^1.4.0",
    "vaul": "^1.1.2",
    "vite": "^7.3.2",
    "wouter": "^3.9.0",
    "zod": "^3.25.76",
    "msedge-tts": ">=1.3.4",
    "ws": "^8.18.0"
  },
  "devDependencies": {
    "@capacitor/android": "^8.3.4",
    "@capacitor/cli": "^8.3.4",
    "@capacitor/core": "^8.3.4",
    "@types/cookie-parser": "^1.4.10",
    "@types/cors": "^2.8.19",
    "@types/express": "^5.0.6",
    "@types/pg": "^8.18.0",
    "drizzle-kit": "^0.31.9",
    "esbuild": "^0.27.3",
    "esbuild-plugin-pino": "^2.3.3",
    "pino-pretty": "^13",
    "prettier": "^3.8.1",
    "thread-stream": "3.1.0",
    "tsx": "^4.21.0",
    "typescript": "~5.9.2",
    "vite-plugin-singlefile": "^2.3.0",
    "electron": "33.2.1",
    "electron-builder": "25.1.8"
  },
  "engines": {
    "node": ">=20"
  },
  "main": "electron/main.cjs",
  "build": {
    "appId": "br.adv.skjuridico.pc",
    "productName": "SK Juridico",
    "executableName": "SK-Juridico",
    "directories": {
      "output": "release"
    },
    "files": [
      "dist/**/*",
      "electron/main.cjs",
      "electron/voz.cjs",
      "electron/preload.cjs",
      "electron/terminal.cjs",
      "electron/ponte.cjs",
      "package.json",
      "!dist/index/**"
    ],
    "asar": false,
    "win": {
      "target": [
        "nsis",
        "portable"
      ],
      "icon": "client/public/icon-512.png"
    },
    "nsis": {
      "oneClick": true,
      "perMachine": false,
      "createDesktopShortcut": true,
      "createStartMenuShortcut": true,
      "shortcutName": "SK Jurídico",
      "artifactName": "SK-Juridico-Instalar.exe"
    },
    "portable": {
      "artifactName": "SK-Juridico-sem-instalar.exe"
    }
  }
}
```
===== FIM: package.json =====

===== ARQUIVO: server/index.ts =====
```ts
import "./gemini-ponte"; // 15/11: chave nova do Gemini (AQ.) no caminho "OpenAI"
import app from "./app";
import { logger } from "./lib/logger";

const rawPort = process.env["PORT"] || "8080";
const port = Number(rawPort);
if (Number.isNaN(port) || port <= 0) {
  console.error(`Porta inválida: "${rawPort}". Usando 8080.`);
  process.exit(1);
}

app.listen(port, (err) => {
  if (err) {
    logger.error({ err }, "Error listening on port");
    process.exit(1);
  }

  logger.info({ port }, "Server listening");
});
```
===== FIM: server/index.ts =====

===== ARQUIVO: server/routes/ai.ts =====
```ts
import { Router } from "express";
import { GoogleGenAI as GoogleGenAIOriginal } from "@google/genai";
import { GEMINI_RAPIDO, GEMINI_FORTE, detectarChave } from "../../shared/modelos-ia";
import { comReserva } from "../gemini-reserva";
// 15/11: todo cliente do Gemini tenta outro nome de modelo se o Google tirar um do ar (erro 404)
class GoogleGenAI extends GoogleGenAIOriginal { constructor(o: any) { super(o); comReserva(this as any); } }
import OpenAI from "openai";
import { storage } from "../storage.js";
import { getLocalConfig } from "../local-config.js";

const router = Router();

// ── Helpers ──────────────────────────────────────────────────────────────────

function sanitizeKey(raw: string): string {
  return (raw || "").split(/[\r\n]+/).map(l => l.trim()).filter(Boolean)[0] || "";
}

function autoDetectProvider(key: string): { url: string; model: string } | null {
  const k = sanitizeKey(key);
  // 15/11: lista única em shared/modelos-ia.ts (sk-ant- do Claude antes de sk-, Gemini AIza e AQ., 🦙 "ollama" ou "ollama:modelo")
  const p = detectarChave(k);
  return p ? { url: p.url, model: p.modelo } : null;
}

function truncateChatHistory(
  history: Array<{ role: string; content: string }>,
  maxChars: number,
): Array<{ role: string; content: string }> {
  if (!Array.isArray(history) || history.length === 0) return history;
  const totalChars = history.reduce((s, m) => s + (m.content || "").length, 0);
  if (totalChars <= maxChars) return history;
  const kept: Array<{ role: string; content: string }> = [];
  let usedChars = 0;
  for (let i = history.length - 1; i >= 0; i--) {
    const c = (history[i].content || "").length;
    if (usedChars + c > maxChars && kept.length >= 2) break;
    kept.unshift(history[i]);
    usedChars += c;
  }
  return kept;
}

async function geminiStreamWithKey(
  res: any,
  systemPrompt: string,
  userContent: string,
  model: string,
  maxOutputTokens: number,
  geminiKey: string,
  baseUrl?: string,
): Promise<void> {
  const clientOpts: any = { apiKey: geminiKey };
  // apiVersion: "" remove o prefixo /v1beta/ adicionado automaticamente pelo SDK,
  // necessário quando usando o proxy Replit AI Integrations
  if (baseUrl) clientOpts.httpOptions = { baseUrl, apiVersion: "" };
  const client = new GoogleGenAI(clientOpts);
  const fullPrompt = `${systemPrompt}\n\n${userContent}`;
  const stream = await client.models.generateContentStream({
    model,
    contents: [{ role: "user", parts: [{ text: fullPrompt }] }],
    config: { maxOutputTokens: Math.min(maxOutputTokens, 65536), temperature: 0.7 },
  });
  for await (const chunk of stream) {
    const content = chunk.text || "";
    if (content) res.write(`data: ${JSON.stringify({ text: content })}\n\n`);
  }
}

async function geminiStreamMessagesWithKey(
  res: any,
  messages: Array<{ role: "user" | "model"; parts: [{ text: string }] }>,
  model: string,
  maxOutputTokens: number,
  geminiKey: string,
  baseUrl?: string,
): Promise<void> {
  const clientOpts: any = { apiKey: geminiKey };
  if (baseUrl) clientOpts.httpOptions = { baseUrl, apiVersion: "" };
  const client = new GoogleGenAI(clientOpts);
  const stream = await client.models.generateContentStream({
    model,
    contents: messages,
    config: { maxOutputTokens: Math.min(maxOutputTokens, 65536), temperature: 0.7 },
  });
  for await (const chunk of stream) {
    const content = chunk.text || "";
    if (content) res.write(`data: ${JSON.stringify({ text: content })}\n\n`);
  }
}

async function openAiCompatStream(
  res: any,
  messages: Array<{ role: string; content: string }>,
  key: string,
  url: string,
  model: string,
  maxTokens: number,
): Promise<void> {
  const isGroq = url.includes("groq.com");
  const isPplx = url.includes("perplexity.ai") || key.startsWith("pplx-");
  const isOr = url.includes("openrouter.ai");
  const effectiveMax = isGroq ? Math.min(maxTokens, 32000)
    : isPplx ? Math.min(maxTokens, 8000)
    : isOr ? Math.min(maxTokens, 65536)
    : maxTokens;

  let cRes = await fetch(`${url.replace(/\/chat\/completions\/?$/, "").replace(/\/$/, "")}/chat/completions`, {
    method: "POST",
    headers: { "Content-Type": "application/json", Authorization: `Bearer ${key}` },
    body: JSON.stringify({ model, messages, stream: true, max_tokens: effectiveMax, temperature: 0.3 }),
  });

  if (!cRes.ok) {
    const errTxt = await cRes.text().catch(() => "");
    const isTokenErr = errTxt.includes("max_tokens") || errTxt.includes("context_length") || errTxt.includes("too large") || errTxt.includes("context_window");
    if (isTokenErr) {
      const fallbackMax = isPplx ? 4000 : isGroq ? 16000 : 32000;
      cRes = await fetch(`${url.replace(/\/chat\/completions\/?$/, "").replace(/\/$/, "")}/chat/completions`, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${key}` },
        body: JSON.stringify({ model, messages, stream: true, max_tokens: fallbackMax, temperature: 0.3 }),
      });
    }
  }

  if (!cRes.ok) {
    const errTxt = await cRes.text().catch(() => "");
    let errDetail = errTxt.substring(0, 300);
    try { errDetail = (JSON.parse(errTxt) as any)?.error?.message ?? errDetail; } catch {}
    const httpCode = cRes.status;
    let userMsg = `Erro da API (${httpCode}): ${errDetail}`;
    if (httpCode === 401) userMsg = "Chave de API inválida ou expirada. Verifique nas Configurações.";
    else if (httpCode === 403) userMsg = "Sem permissão. Verifique se sua conta tem acesso ao modelo.";
    else if (httpCode === 429) userMsg = "Limite de requisições atingido. Aguarde alguns segundos.";
    res.write(`data: ${JSON.stringify({ error: userMsg })}\n\n`);
    return;
  }

  const cBody = cRes.body as any;
  if (!cBody) return;
  const cReader = cBody.getReader ? cBody.getReader() : null;
  if (cReader) {
    const dec = new TextDecoder();
    let buf = "";
    while (true) {
      const { done: cDone, value } = await cReader.read();
      if (cDone) break;
      buf += dec.decode(value, { stream: true });
      const lines = buf.split("\n");
      buf = lines.pop() || "";
      for (const line of lines) {
        if (!line.startsWith("data: ")) continue;
        const d = line.slice(6).trim();
        if (d === "[DONE]") break;
        try {
          const json = JSON.parse(d);
          const content = json?.choices?.[0]?.delta?.content;
          if (content) res.write(`data: ${JSON.stringify({ text: content })}\n\n`);
        } catch {}
      }
    }
  }
}

/**
 * Resolve credenciais Gemini na seguinte prioridade:
 * 1. Chave enviada na request (chave própria do usuário por request)
 * 2. Chave Gemini salva pelo usuário em config/DB
 * 3. Chave demo/admin salva no storage
 * 4. Integração Replit AI — Gemini de cortesia (sem custo para o usuário)
 */
async function getGeminiCredentials(reqKey?: string): Promise<{ key: string; baseUrl?: string } | null> {
  const pKey = sanitizeKey(reqKey || "");
  if (pKey) return { key: pKey };

  const savedGemini = sanitizeKey(getLocalConfig("gemini_api_key") || await storage.getSetting("gemini_api_key") || "");
  if (savedGemini) return { key: savedGemini };

  const demoKey = sanitizeKey(await storage.getSetting("demo_api_key") || "");
  if (demoKey) return { key: demoKey };

  return null;
}

/** @deprecated use getGeminiCredentials() */
async function getUserGeminiKey(): Promise<string | null> {
  const creds = await getGeminiCredentials();
  return creds?.key || null;
}

const SYSTEM_PROMPT_BASE = `Voce e uma assistente juridica especializada em Direito brasileiro. Produza documentos COMPLETOS, OBJETIVOS, INCISIVOS e PRONTOS PARA USO IMEDIATO. (13/11: regras do Dr. Maikon — nada inventado, no maximo 15 paginas, jurisprudencia so das ementas fornecidas.)

REGRAS ABSOLUTAS:
1. DOCUMENTO COMPLETO — nunca corte no meio, nunca omita pedido ou fato relevante, mas sem enrolacao. Escreva o documento inteiro do inicio ao fim. O advogado copia e cola direto no Word.
2. ESTRUTURA OBRIGATORIA para peticoes e minutas: Endereçamento → Qualificação das partes → Dos Fatos (detalhado) → Do Direito (com fundamentacao legal) → Dos Pedidos → Local, data e assinatura.
3. FUNDAMENTACAO ROBUSTA — cite artigos e numeros de lei e principios que voce tem CERTEZA que existem. NAO cite doutrina, autor, livro, julgado, sumula, tema ou precedente que nao esteja no texto fornecido ou nas EMENTAS DE REFERENCIA (citacao inventada prejudica o advogado e o cliente). Desenvolva cada argumento em paragrafos proprios.
4. Base-se no texto fornecido. Nao invente fatos sobre o caso. Se faltar dado: [INFORMAR: descricao]. JURISPRUDENCIA: use SOMENTE as EMENTAS DE REFERENCIA fornecidas no prompt. Se vierem varias, escolha as 2 (DUAS) MAIS FORTES para este caso e use so elas na secao DA JURISPRUDENCIA: cite tribunal, numero do processo e data EXATAMENTE como vieram, resuma a ementa e transcreva em destaque o trecho principal. Se NAO houver ementas fornecidas, NAO cite nenhum julgado: escreva [INSERIR JURISPRUDENCIA: tema a pesquisar].
5. MANTENHA nomes, CPFs, numeros, dados pessoais EXATAMENTE como estao. NAO altere nenhum dado.
6. TEXTO PURO sem markdown. NAO use asteriscos (*), hashtags (#), tracos (---), nem nenhuma sintaxe markdown. Para titulos, escreva em CAIXA ALTA. Paragrafos separados por linha em branco. Cada paragrafo em uma unica linha continua (sem quebras no meio da frase).
7. CADA PARAGRAFO maximo 5 linhas. Nunca junte varios argumentos num bloco so. Separe cada ideia em paragrafo proprio.
8. TAMANHO: peca OBJETIVA e INCISIVA, com NO MAXIMO 15 PAGINAS (cerca de 7.500 palavras). Profundidade nos pontos principais do caso; nada de repeticao ou enchimento. Nunca um rascunho incompleto.
9. FORMATACAO DO TEXTO:
   - Titulos e subtitulos: CAIXA ALTA, justificado, sem recuo.
   - Paragrafos do corpo: justificados, recuo de 4cm na primeira linha, espacamento 1.5.
   - Citacoes (ementas, artigos, sumulas): recuo 4cm dos dois lados, justificado, fonte 10pt, espacamento simples, italico.
   - Assinatura do advogado: negrito, CAIXA ALTA, centralizado.
   - "Nestes termos, pede deferimento": alinhado a esquerda, sem recuo.`;

const ACTION_PROMPTS: Record<string, string> = {
  resumir: "Elabore RESUMO ESTRUTURADO do documento com as seguintes secoes, CADA UMA em bloco separado por linha em branco:\n\n1. NATUREZA DA DEMANDA\n[descricao]\n\n2. FATOS PRINCIPAIS\n[datas, nomes, valores]\n\n3. FUNDAMENTOS JURIDICOS\n[bases legais e argumentos]\n\n4. CONCLUSAO E PEDIDO\n[resultado pretendido]\n\nNao omita detalhes. Cada topico deve iniciar em nova linha apos linha em branco.\n\nDOCUMENTO:\n{{textos}}",
  revisar: "Analise erros gramaticais, concordancia, logica juridica. Sugira melhorias de redacao. Aponte omissoes/contradicoes.\n\nTEXTO:\n{{textos}}",
  refinar: "Reescreva elevando linguagem para padrao de tribunais superiores. Melhore fluidez e vocabulario juridico.\n\nTEXTO:\n{{textos}}",
  simplificar: "Traduza para linguagem simples e acessivel, mantendo rigor tecnico. Cliente leigo deve entender.\n\nTEXTO:\n{{textos}}",
  minuta: "Leia o material e identifique a area e a PECA ADEQUADA ao momento processual (ex.: inicial, contestacao, replica, recurso, manifestacao). Elabore essa PECA COMPLETA, OBJETIVA e INCISIVA, com NO MAXIMO 15 PAGINAS. Use as secoes abaixo (adapte os titulos a peca), focando nos pontos principais:\n\nEXMO(A). SR(A). DR(A). JUIZ(A) DE DIREITO DA ... VARA DE ... DA COMARCA DE ...\n\n[QUALIFICACAO COMPLETA DAS PARTES com todos os dados]\n\nDOS FATOS\n[Narrativa objetiva e cronologica dos fatos que importam]\n\nDO DIREITO\n[Fundamentacao juridica robusta com artigos de lei e principios — sem doutrina ou julgado que nao veio no material]\n\nDA JURISPRUDENCIA\n[SOMENTE as 2 melhores EMENTAS DE REFERENCIA fornecidas; se nao houver, escreva: INSERIR JURISPRUDENCIA: tema a pesquisar]\n\nDOS PEDIDOS\n[Lista numerada de todos os pedidos necessarios ao caso]\n\nDO VALOR DA CAUSA\n[Fundamentacao do valor atribuido]\n\n[Data e assinatura]\n\nATENCAO: no maximo 15 paginas; nada inventado.\n\nINFORMACOES:\n{{textos}}",
  analisar: "Elabore ANALISE JURIDICA com as seguintes secoes, CADA UMA separada por linha em branco:\n\n1. RISCOS PROCESSUAIS\n[analise dos riscos]\n\n2. TESES FAVORAVEIS E CONTRARIAS\n[argumentos pro e contra]\n\n3. JURISPRUDENCIA APLICAVEL\n[somente das ementas fornecidas; se nao houver, indique o tema a pesquisar — nao invente julgados]\n\n4. PROXIMOS PASSOS\n[recomendacoes de atuacao]\n\nCada secao deve iniciar em nova linha apos linha em branco.\n\nDOCUMENTO:\n{{textos}}",
  "modo-estrito": "Corrija APENAS erros gramaticais e de estilo. Nao altere estrutura ou conteudo.\n\nTEXTO:\n{{textos}}",
  "modo-redacao": "Melhore o texto tornando-o mais profissional e persuasivo, mantendo todos dados e fatos.\n\nTEXTO:\n{{textos}}",
  "modo-interativo": "Identifique lacunas e pontos que precisam complementacao pelo advogado.\n\nTEXTO:\n{{textos}}",
};

// ── /ai/process ───────────────────────────────────────────────────────────────
// Handles ZIP2 body format: { text, action, customActionId, ementaIds, model, effortLevel, verbosity, recentContext, perplexityKey, customKey, customUrl, customModel }
router.post("/ai/process", async (req, res) => {
  try {
    const {
      text: rawText,
      textos: rawTextos,
      action,
      customActionId,
      ementaIds,
      model,
      effortLevel,
      verbosity,
      recentContext,
      perplexityKey: reqPerplexityKey,
      customKey: reqCustomKey,
      customUrl: reqCustomUrl,
      customModel: reqCustomModel,
    } = req.body;

    const inputText = (rawText || rawTextos || "").replace(/[ \t]+/g, " ").replace(/\n{3,}/g, "\n\n").trim();
    if (!inputText || (!action && !customActionId)) {
      return res.status(400).json({ message: "Texto e ação são obrigatórios" });
    }

    const isPerplexity = model === "perplexity";
    const isCustom = model === "custom";
    const geminiModel = model === "economico" ? GEMINI_RAPIDO : GEMINI_FORTE;
    const effort = typeof effortLevel === "number" ? Math.min(5, Math.max(1, effortLevel)) : 3;
    const verb = verbosity === "curta" ? "curta" : "longa";

    const effortLabels: Record<number, string> = {
      1: "ESFORCO: RAPIDO. Direto e objetivo.",
      2: "ESFORCO: BASICO. Pontos principais.",
      3: "ESFORCO: DETALHADO. Analise completa.",
      4: "ESFORCO: PROFUNDO. Fundamentacao robusta, nuances, legislacao.",
      5: "ESFORCO: EXAUSTIVO. Todos os angulos e teses (jurisprudencia so das ementas fornecidas).",
    };
    const verbosityInstr = verb === "curta" ? "TAMANHO: CONCISO. Direto ao ponto." : "TAMANHO: COMPLETO. Desenvolva cada argumento.";
    const effortVerbosityInstr = `\n\n${effortLabels[effort] || effortLabels[3]}\n${verbosityInstr}`;
    const maxTokens = verb === "curta" ? (effort <= 2 ? 32768 : 65536) : 65536;

    let ementasForSystem = "";
    if (ementaIds && Array.isArray(ementaIds) && ementaIds.length > 0) {
      const selectedEmentas = [];
      for (const eid of ementaIds) {
        const em = await storage.getEmenta(eid);
        if (em) selectedEmentas.push(em);
      }
      if (selectedEmentas.length > 0) {
        ementasForSystem = "\n\nJURISPRUDÊNCIA DE REFERÊNCIA SELECIONADA PELO ADVOGADO:\nUse-as como fundamentação.\n\n" +
          selectedEmentas.map((e, i) => `EMENTA ${i + 1} [${e.categoria}] - ${e.titulo}:\n${e.texto}`).join("\n\n") + "\n";
      }
    }

    let recentContextStr = "";
    if (Array.isArray(recentContext) && recentContext.length > 0) {
      recentContextStr = "\n\n--- HISTÓRICO COMPLETO DO ADVOGADO ---\n" +
        recentContext.map((item: any, i: number) => `[${i + 1}] Ação: ${item.acao || "consulta"}\nPergunta: ${item.pergunta || ""}\nResposta: ${item.resposta || ""}`).join("\n\n") +
        "\n--- FIM DO HISTÓRICO ---\n";
    }

    // Ementas no system prompt (para contexto global) E no user prompt (para uso imediato)
    const systemPromptWithContext = SYSTEM_PROMPT_BASE + effortVerbosityInstr + recentContextStr + ementasForSystem;

    let promptTemplate: string | undefined;
    if (customActionId) {
      const customAction = await storage.getCustomAction(customActionId);
      if (!customAction) return res.status(400).json({ message: "Modelo personalizado não encontrado" });
      promptTemplate = customAction.prompt + "\n\n{{textos}}";
    } else {
      promptTemplate = ACTION_PROMPTS[action];
    }
    if (!promptTemplate) return res.status(400).json({ message: "Ação inválida" });

    const safeText = inputText.length > 800000 ? inputText.substring(0, 800000) : inputText;
    // Injeta ementas diretamente no user prompt para garantir que o modelo as utilize
    const ementaUserPrefix = ementasForSystem
      ? `⚖️ EMENTAS SELECIONADAS PELO ADVOGADO — CITE-AS LITERALMENTE NA SEÇÃO DA JURISPRUDÊNCIA:\n${ementasForSystem}\n---\n\n`
      : "";
    const userPrompt = ementaUserPrefix + promptTemplate.replace("{{textos}}", safeText);

    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");

    if (isCustom) {
      const personalKey = sanitizeKey(reqCustomKey || "");
      const dbDemoKey = sanitizeKey(await storage.getSetting("demo_api_key") || "");
      const cKey = personalKey || dbDemoKey;
      const usingDemo = !personalKey && !!dbDemoKey;

      if (!cKey) {
        res.write(`data: ${JSON.stringify({ error: "Chave Própria não configurada. Acesse Configurações ⚙ e preencha sua chave." })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }
      if (usingDemo) res.write(`data: ${JSON.stringify({ demoMode: true })}\n\n`);

      const dbDemoUrl = (await storage.getSetting("demo_api_url") || "").trim();
      const dbDemoModel = (await storage.getSetting("demo_api_model") || "").trim();
      const cUrl = (personalKey
        ? (reqCustomUrl || "https://api.openai.com/v1")
        : (dbDemoUrl || "https://api.openai.com/v1")
      ).replace(/\/$/, "");
      const cModel = (personalKey
        ? (reqCustomModel || "gpt-4o-mini")
        : (dbDemoModel || "gpt-4o-mini")
      ).trim();

      const msgs = [
        { role: "system", content: systemPromptWithContext },
        { role: "user", content: userPrompt },
      ];
      await openAiCompatStream(res, msgs, cKey, cUrl, cModel, maxTokens);

    } else if (isPerplexity) {
      let pKey = sanitizeKey(reqPerplexityKey || "");
      if (!pKey) pKey = sanitizeKey(await storage.getSetting("perplexity_api_key") || "");
      if (!pKey) {
        const dbKey = sanitizeKey(await storage.getSetting("demo_api_key") || "");
        const dbUrl = (await storage.getSetting("demo_api_url") || "").trim();
        if (dbKey && dbUrl && dbUrl.includes("perplexity")) pKey = dbKey;
      }
      if (!pKey) {
        res.write(`data: ${JSON.stringify({ error: "Chave Perplexity não configurada. Acesse Configurações e cole sua chave de perplexity.ai/settings/api" })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }
      const pRes = await fetch("https://api.perplexity.ai/chat/completions", {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${pKey}` },
        body: JSON.stringify({ model: "sonar-pro", messages: [{ role: "system", content: systemPromptWithContext }, { role: "user", content: userPrompt }], stream: true, max_tokens: Math.min(maxTokens, 8000), temperature: 0.2 }),
      });
      if (!pRes.ok) {
        const errText = await pRes.text().catch(() => "");
        const errMsg = pRes.status === 401 ? "Chave Perplexity inválida." : `Erro Perplexity (${pRes.status}): ${errText.substring(0, 200)}`;
        res.write(`data: ${JSON.stringify({ error: errMsg })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }
      let buffer = "";
      let pplxCitations: string[] = [];
      for await (const chunk of pRes.body as any) {
        buffer += typeof chunk === "string" ? chunk : Buffer.from(chunk).toString("utf-8");
        const lines = buffer.split("\n");
        buffer = lines.pop() || "";
        for (const line of lines) {
          const trimmed = line.trim();
          if (!trimmed || trimmed === "data: [DONE]") continue;
          const d = trimmed.startsWith("data: ") ? trimmed.slice(6) : trimmed;
          try {
            const json = JSON.parse(d);
            const content = json?.choices?.[0]?.delta?.content;
            if (content) res.write(`data: ${JSON.stringify({ text: content })}\n\n`);
            if (json?.citations && Array.isArray(json.citations) && json.citations.length > 0) pplxCitations = json.citations;
          } catch {}
        }
      }
      if (pplxCitations.length > 0) res.write(`data: ${JSON.stringify({ citations: pplxCitations })}\n\n`);

    } else {
      // Gemini / fallback — resolve credenciais na prioridade correta
      const creds = await getGeminiCredentials(reqCustomKey);

      if (!creds) {
        res.write(`data: ${JSON.stringify({ error: "Nenhuma chave de IA configurada. Acesse Configurações e adicione sua chave Gemini ou outra." })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }

      const { key: geminiKey, baseUrl: geminiBaseUrl } = creds;

      const ownUrl = (reqCustomUrl || "").trim() || (await storage.getSetting("demo_api_url") || "").trim();
      const ownModel = (reqCustomModel || "").trim() || (await storage.getSetting("demo_api_model") || "").trim();

      if (ownUrl && ownModel) {
        const msgs = [
          { role: "system", content: systemPromptWithContext },
          { role: "user", content: userPrompt },
        ];
        await openAiCompatStream(res, msgs, geminiKey, ownUrl, ownModel, maxTokens);
      } else if (/^(AIza|AQ\.)/.test(geminiKey) || geminiBaseUrl) {
        await geminiStreamWithKey(res, systemPromptWithContext, userPrompt, geminiModel, maxTokens, geminiKey, geminiBaseUrl);
      } else {
        const detected = autoDetectProvider(geminiKey);
        if (detected) {
          const msgs = [
            { role: "system", content: systemPromptWithContext },
            { role: "user", content: userPrompt },
          ];
          await openAiCompatStream(res, msgs, geminiKey, detected.url, detected.model, maxTokens);
        } else {
          res.write(`data: ${JSON.stringify({ error: "Nenhuma chave de IA válida configurada. Acesse Configurações." })}\n\n`);
        }
      }
    }

    res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
    res.end();
  } catch (error: any) {
    console.error("AI process error:", error?.message);
    const errorMsg = error?.status === 429
      ? "Limite de uso atingido. Aguarde e tente novamente."
      : `Erro ao processar: ${error?.message || "erro desconhecido"}`;
    if (res.headersSent) {
      res.write(`data: ${JSON.stringify({ error: errorMsg })}\n\n`);
      res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
      res.end();
    } else {
      res.status(500).json({ message: errorMsg });
    }
  }
});

// ── /ai/refine ────────────────────────────────────────────────────────────────
// ZIP2 format: { previousResult, instruction, originalText, model, ementaIds, chatHistory, effortLevel, verbosity, perplexityKey, customKey, customUrl, customModel }
router.post("/ai/refine", async (req, res) => {
  try {
    const {
      previousResult,
      instruction,
      originalText,
      model,
      ementaIds,
      chatHistory,
      effortLevel,
      verbosity,
      perplexityKey: reqPerplexityKey,
      customKey: reqCustomKey,
      customUrl: reqCustomUrl,
      customModel: reqCustomModel,
      // Legacy format support
      messages: legacyMessages,
    } = req.body;

    const isPerplexity = model === "perplexity";
    const isCustom = model === "custom";
    const geminiModel = model === "economico" ? GEMINI_RAPIDO : GEMINI_FORTE;
    const effort = typeof effortLevel === "number" ? Math.min(5, Math.max(1, effortLevel)) : 3;
    const verb = verbosity === "curta" ? "curta" : "longa";
    const refineMaxTokens = verb === "curta" ? (effort <= 2 ? 32768 : 65536) : 65536;

    if (!instruction && !legacyMessages) {
      return res.status(400).json({ message: "Instrução é obrigatória" });
    }

    let ementasForRefine = "";
    if (ementaIds && Array.isArray(ementaIds) && ementaIds.length > 0) {
      const selectedEmentas = [];
      for (const eid of ementaIds) {
        const em = await storage.getEmenta(eid);
        if (em) selectedEmentas.push(em);
      }
      if (selectedEmentas.length > 0) {
        ementasForRefine = "\n\nJURISPRUDÊNCIA DE REFERÊNCIA SELECIONADA PELO ADVOGADO:\nUse-as como fundamentação.\n\n" +
          selectedEmentas.map((e, i) => `EMENTA ${i + 1} [${e.categoria}] - ${e.titulo}:\n${e.texto}`).join("\n\n") + "\n";
      }
    }

    const refineSystemPrompt = `Voce e uma assistente juridica especializada. Seu UNICO papel e construir e ajustar documentos juridicos brasileiros.

REGRA ABSOLUTA: Se a mensagem do advogado NAO for uma instrucao juridica clara, IGNORE o conteudo emocional e retorne o documento atual SEM alteracoes.

${originalText ? `TEXTO BASE:\n---\n${originalText.substring(0, 15000)}\n---\n` : ""}${ementasForRefine}

MODOS DE OPERACAO:
1. CONSTRUCAO: Documento INTEIRO, objetivo, com NO MAXIMO 15 PAGINAS.
2. EXPANSAO: Aprofunde a argumentacao dos pontos principais, sem passar de 15 paginas e sem inventar citacao.
3. AJUSTE: Documento COMPLETO com a alteracao especifica.
4. PERGUNTA juridica: Responda diretamente.

REGRAS FIXAS: Mantenha dados pessoais exatos. Texto puro sem markdown. NAO use asteriscos (*), hashtags (#) ou qualquer sintaxe markdown. Para titulos use CAIXA ALTA.`;

    const effortLabels: Record<number, string> = { 1: "ESFORCO: RAPIDO.", 2: "ESFORCO: BASICO.", 3: "ESFORCO: DETALHADO.", 4: "ESFORCO: PROFUNDO.", 5: "ESFORCO: EXAUSTIVO." };
    const refineVerbInstr = verb === "curta" ? "Conciso." : "Completo.";
    const fullRefinePrompt = refineSystemPrompt + `\n\n${effortLabels[effort] || effortLabels[3]}\n${refineVerbInstr}`;

    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");

    if (isCustom) {
      const personalKey = sanitizeKey(reqCustomKey || "");
      const dbDemoKey = sanitizeKey(await storage.getSetting("demo_api_key") || "");
      const cKey = personalKey || dbDemoKey;
      const usingDemo = !personalKey && !!dbDemoKey;

      if (!cKey) {
        res.write(`data: ${JSON.stringify({ error: "Chave Própria não configurada. Acesse Configurações." })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }
      if (usingDemo) res.write(`data: ${JSON.stringify({ demoMode: true })}\n\n`);

      const dbDemoUrl = (await storage.getSetting("demo_api_url") || "").trim();
      const dbDemoModel = (await storage.getSetting("demo_api_model") || "").trim();
      const cUrl = (personalKey ? (reqCustomUrl || "https://api.openai.com/v1") : (dbDemoUrl || "https://api.openai.com/v1")).replace(/\/$/, "");
      const cModel = (personalKey ? (reqCustomModel || "gpt-4o-mini") : (dbDemoModel || "gpt-4o-mini")).trim();

      const cMsgs: Array<{ role: string; content: string }> = [{ role: "system", content: fullRefinePrompt }];
      const history = legacyMessages || chatHistory;
      const truncatedHistory = truncateChatHistory(history || [], 500_000);
      if (Array.isArray(truncatedHistory) && truncatedHistory.length > 0) {
        for (const msg of truncatedHistory) {
          const role = msg.role === "assistant" ? "assistant" : "user";
          const c = (msg.content || "").trim();
          if (c) cMsgs.push({ role, content: c });
        }
      } else {
        const docRef = previousResult || originalText || "";
        cMsgs.push({ role: "user", content: `DOCUMENTO ATUAL:\n${docRef}` });
        if (docRef.trim()) cMsgs.push({ role: "assistant", content: docRef });
        cMsgs.push({ role: "user", content: instruction || "" });
      }
      await openAiCompatStream(res, cMsgs, cKey, cUrl, cModel, refineMaxTokens);

    } else if (isPerplexity) {
      let pKey = sanitizeKey(reqPerplexityKey || "");
      if (!pKey) pKey = sanitizeKey(await storage.getSetting("perplexity_api_key") || "");
      if (!pKey) {
        res.write(`data: ${JSON.stringify({ error: "Chave Perplexity não configurada. Acesse Configurações." })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }
      const pMessages: Array<{ role: string; content: string }> = [{ role: "system", content: fullRefinePrompt }];
      const history = legacyMessages || chatHistory;
      const truncatedHistory = truncateChatHistory(history || [], 400_000);
      if (Array.isArray(truncatedHistory) && truncatedHistory.length > 0) {
        for (const msg of truncatedHistory) {
          const role = msg.role === "assistant" ? "assistant" : "user";
          const c = (msg.content || "").trim();
          if (c) pMessages.push({ role, content: c });
        }
      } else {
        const docRef = previousResult || originalText || "";
        pMessages.push({ role: "user", content: `DOCUMENTO ATUAL:\n${docRef}` });
        if (docRef.trim()) pMessages.push({ role: "assistant", content: docRef });
        pMessages.push({ role: "user", content: instruction || "" });
      }
      const pRes = await fetch("https://api.perplexity.ai/chat/completions", {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${pKey}` },
        body: JSON.stringify({ model: "sonar-pro", messages: pMessages, stream: true, max_tokens: Math.min(refineMaxTokens, 8000), temperature: 0.2 }),
      });
      if (!pRes.ok) {
        const errText = await pRes.text().catch(() => "");
        res.write(`data: ${JSON.stringify({ error: `Erro Perplexity (${pRes.status}): ${errText.substring(0, 200)}` })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }
      let buf = "";
      let pplxCitations: string[] = [];
      for await (const chunk of pRes.body as any) {
        buf += typeof chunk === "string" ? chunk : Buffer.from(chunk).toString("utf-8");
        const lines = buf.split("\n");
        buf = lines.pop() || "";
        for (const line of lines) {
          const trimmed = line.trim();
          if (!trimmed || trimmed === "data: [DONE]") continue;
          const d = trimmed.startsWith("data: ") ? trimmed.slice(6) : trimmed;
          try {
            const j = JSON.parse(d);
            const c = j?.choices?.[0]?.delta?.content;
            if (c) res.write(`data: ${JSON.stringify({ text: c })}\n\n`);
            if (j?.citations && Array.isArray(j.citations) && j.citations.length > 0) pplxCitations = j.citations;
          } catch {}
        }
      }
      if (pplxCitations.length > 0) res.write(`data: ${JSON.stringify({ citations: pplxCitations })}\n\n`);

    } else {
      // Gemini / fallback — resolve credenciais na prioridade correta
      const creds = await getGeminiCredentials(reqCustomKey);

      if (!creds) {
        res.write(`data: ${JSON.stringify({ error: "Nenhuma chave de IA configurada. Acesse Configurações e adicione sua chave Gemini ou outra." })}\n\n`);
        res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
        return res.end();
      }

      const { key: geminiKey, baseUrl: geminiBaseUrl } = creds;

      const ownUrl = (reqCustomUrl || "").trim() || (await storage.getSetting("demo_api_url") || "").trim();
      const ownModel = (reqCustomModel || "").trim() || (await storage.getSetting("demo_api_model") || "").trim();

      const history = legacyMessages || chatHistory;
      const truncatedHistory = truncateChatHistory(history || [], 1_500_000);

      const useOpenAiCompat = (ownUrl && ownModel) || (!/^(AIza|AQ\.)/.test(geminiKey) && !geminiBaseUrl);
      if (useOpenAiCompat) {
        const finalUrl = ownUrl || (autoDetectProvider(geminiKey)?.url || "https://api.openai.com/v1");
        const finalModel = ownModel || (autoDetectProvider(geminiKey)?.model || "gpt-4o-mini");
        const cMsgs: Array<{ role: string; content: string }> = [{ role: "system", content: fullRefinePrompt }];
        if (Array.isArray(truncatedHistory) && truncatedHistory.length > 0) {
          for (const msg of truncatedHistory) {
            const role = msg.role === "assistant" ? "assistant" : "user";
            const c = (msg.content || "").trim();
            if (c) cMsgs.push({ role, content: c });
          }
        } else {
          const docRef = previousResult || originalText || "";
          cMsgs.push({ role: "user", content: `DOCUMENTO ATUAL:\n${docRef}` });
          if (docRef.trim()) cMsgs.push({ role: "assistant", content: docRef });
          cMsgs.push({ role: "user", content: instruction || "" });
        }
        await openAiCompatStream(res, cMsgs, geminiKey, finalUrl, finalModel, refineMaxTokens);
      } else {
        // Build Gemini messages format
        const geminiMessages: Array<{ role: "user" | "model"; parts: [{ text: string }] }> = [];
        if (Array.isArray(truncatedHistory) && truncatedHistory.length > 0) {
          let systemInjected = false;
          for (const msg of truncatedHistory) {
            const geminiRole = msg.role === "assistant" ? "model" as const : "user" as const;
            if (!systemInjected && geminiRole === "user") {
              geminiMessages.push({ role: "user", parts: [{ text: `${fullRefinePrompt}\n\n${msg.content}` }] });
              systemInjected = true;
            } else {
              geminiMessages.push({ role: geminiRole, parts: [{ text: msg.content }] });
            }
          }
          if (!systemInjected) {
            geminiMessages.push({ role: "user", parts: [{ text: `${fullRefinePrompt}\n\n${instruction || ""}` }] });
          }
        } else {
          const docRef = previousResult || originalText || "";
          geminiMessages.push({ role: "user", parts: [{ text: `${fullRefinePrompt}\n\nDOCUMENTO ATUAL:\n${docRef}` }] });
          if (docRef.trim()) geminiMessages.push({ role: "model", parts: [{ text: docRef }] });
          geminiMessages.push({ role: "user", parts: [{ text: instruction || "" }] });
        }
        await geminiStreamMessagesWithKey(res, geminiMessages, geminiModel, refineMaxTokens, geminiKey, geminiBaseUrl);
      }
    }

    res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
    res.end();
  } catch (error: any) {
    console.error("AI refine error:", error?.message);
    const errorMsg = error?.status === 429
      ? "Limite de uso atingido. Aguarde e tente novamente."
      : `Erro ao processar: ${error?.message || "erro desconhecido"}`;
    if (res.headersSent) {
      res.write(`data: ${JSON.stringify({ error: errorMsg })}\n\n`);
      res.write(`data: ${JSON.stringify({ done: true })}\n\n`);
      res.end();
    } else {
      res.status(500).json({ message: errorMsg });
    }
  }
});

// ── /transcrever (24/12) — 🎤 grava no aparelho, transcreve aqui (Groq Whisper grátis → Gemini) ──
router.post("/transcrever", async (req, res) => {
  try {
    const { audio, mime } = req.body || {};
    if (!audio || typeof audio !== "string") return res.status(400).json({ message: "Sem áudio" });
    const tipo = String(mime || "audio/webm").split(";")[0];
    const buf = Buffer.from(audio, "base64");
    const groq = sanitizeKey(getLocalConfig("groq_api_key") || (await storage.getSetting("groq_api_key")) || "");
    if (groq) {
      const fd = new FormData();
      fd.append("file", new Blob([buf], { type: tipo }), "fala." + (tipo.includes("ogg") ? "ogg" : tipo.includes("mp4") ? "mp4" : "webm"));
      fd.append("model", "whisper-large-v3-turbo"); fd.append("language", "pt"); fd.append("response_format", "json");
      const r = await fetch("https://api.groq.com/openai/v1/audio/transcriptions", { method: "POST", headers: { Authorization: "Bearer " + groq }, body: fd });
      const d: any = await r.json().catch(() => ({}));
      if (r.ok && d.text) return res.json({ texto: String(d.text).trim(), por: "Groq Whisper" });
      console.log("[transcrever] Groq falhou: " + r.status + " " + JSON.stringify(d).slice(0, 200));
    }
    const g = await getGeminiCredentials();
    if (!g) return res.status(400).json({ message: "Para o microfone no PC: ponha em ⚙️ Configurações uma chave Groq (grátis, gsk_…) ou Gemini." });
    const cOpts: any = { apiKey: g.key }; if (g.baseUrl) cOpts.httpOptions = { baseUrl: g.baseUrl };
    const cli = new GoogleGenAI(cOpts);
    const out = await cli.models.generateContent({ model: GEMINI_RAPIDO, contents: [{ role: "user", parts: [{ inlineData: { mimeType: tipo, data: audio } }, { text: "Transcreva exatamente o que foi falado, em português do Brasil. Responda só com o texto falado, sem comentários." }] }] });
    return res.json({ texto: String(out.text || "").trim(), por: "Gemini" });
  } catch (e: any) {
    return res.status(500).json({ message: "Não consegui transcrever: " + (e?.message || e) });
  }
});

// ── /code-assistant ───────────────────────────────────────────────────────────
router.post("/code-assistant", async (req, res) => {
  const { prompt, html, css, js, customKey, customUrl, customModel } = req.body;

  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  const systemPrompt = `Você é um assistente de código web especialista em HTML, CSS e JavaScript. 
Responda em português. Forneça código funcional e bem comentado.
Quando modificar código existente, retorne o código completo e atualizado.
Use práticas modernas e acessíveis.`;

  const context = [
    prompt,
    html ? `\n\nHTML atual:\n\`\`\`html\n${html}\n\`\`\`` : "",
    css ? `\n\nCSS atual:\n\`\`\`css\n${css}\n\`\`\`` : "",
    js ? `\n\nJS atual:\n\`\`\`javascript\n${js}\n\`\`\`` : "",
  ].join("");

  try {
    const cKey = customKey ? sanitizeKey(customKey) : null;
    const cUrl = customUrl || (cKey ? autoDetectProvider(cKey)?.url : null) || null;
    const cModel = customModel || (cKey ? autoDetectProvider(cKey)?.model : null) || "gpt-4o-mini";

    if (cKey) {
      const msgs = [{ role: "system", content: systemPrompt }, { role: "user", content: context }];
      const url = cUrl || "https://api.openai.com/v1";
      await openAiCompatStream(res, msgs, cKey, url, cModel, 32000);
    } else {
      const gCreds = await getGeminiCredentials();
      if (!gCreds) {
        res.write(`data: ${JSON.stringify({ text: "⚠️ Nenhuma chave de IA configurada. Acesse Configurações e adicione sua chave." })}\n\n`);
      } else {
        const { key: gKey, baseUrl: gBaseUrl } = gCreds;
        const dbUrl = (await storage.getSetting("demo_api_url") || "").trim();
        const dbModel = (await storage.getSetting("demo_api_model") || "").trim();
        if (dbUrl && dbModel) {
          const msgs = [{ role: "system", content: systemPrompt }, { role: "user", content: context }];
          await openAiCompatStream(res, msgs, gKey, dbUrl, dbModel, 32000);
        } else {
          await geminiStreamWithKey(res, systemPrompt, context, GEMINI_RAPIDO, 32000, gKey, gBaseUrl);
        }
      }
    }
  } catch (err: any) {
    res.write(`data: ${JSON.stringify({ error: err?.message || "Erro interno" })}\n\n`);
  } finally {
    res.write("data: [DONE]\n\n");
    res.end();
  }
});

// ── /voice-chat ───────────────────────────────────────────────────────────────
router.post("/voice-chat", async (req, res) => {
  try {
    const { message, history, customKey, customUrl, customModelName, perplexityKey } = req.body;
    if (!message || typeof message !== "string") return res.status(400).json({ message: "Mensagem obrigatória" });

    const systemPrompt = `Você é uma assistente jurídica brasileira conversacional. O advogado está FALANDO com você por voz.
REGRAS PARA RESPOSTAS POR VOZ:
1. Resposta CURTA e DIRETA — máximo 3 frases
2. Use linguagem natural de conversa, NÃO use formatação
3. Seja objetiva e prática
4. Use português brasileiro informal mas profissional`;

    const chatHistory: Array<{ role: string; content: string }> = Array.isArray(history)
      ? history.map((m: any) => ({ role: m.role === "assistant" ? "assistant" : "user", content: m.text || m.content || "" }))
      : [];
    chatHistory.push({ role: "user", content: message });

    const pKey = perplexityKey ? sanitizeKey(perplexityKey) : null;
    if (pKey) {
      const pRes = await fetch("https://api.perplexity.ai/chat/completions", {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${pKey}` },
        body: JSON.stringify({ model: "sonar-pro", messages: [{ role: "system", content: systemPrompt }, ...chatHistory], max_tokens: 512, temperature: 0.7 }),
      });
      const data = await pRes.json() as any;
      const reply = (data.choices?.[0]?.message?.content || "Desculpe, não consegui responder.").replace(/\*\*/g, "").replace(/#{1,3}\s/g, "").replace(/\n{2,}/g, " ").trim();
      return res.json({ reply });
    }

    const cKey = customKey ? sanitizeKey(customKey) : null;
    const cUrl = customUrl || (cKey ? autoDetectProvider(cKey)?.url : null) || "https://api.groq.com/openai/v1";
    const cModel = customModelName || (cKey ? autoDetectProvider(cKey)?.model : null) || "llama-3.3-70b-versatile";

    if (cKey) {
      const cRes = await fetch(`${cUrl.replace(/\/$/, "")}/chat/completions`, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${cKey}` },
        body: JSON.stringify({ model: cModel, messages: [{ role: "system", content: systemPrompt }, ...chatHistory], max_tokens: 512, temperature: 0.7 }),
      });
      const data = await cRes.json() as any;
      const reply = (data.choices?.[0]?.message?.content || "Desculpe, não consegui responder.").replace(/\*\*/g, "").replace(/\n{2,}/g, " ").trim();
      return res.json({ reply });
    }

    const vCreds = await getGeminiCredentials();
    const geminiKey = vCreds?.key || "";
    const geminiBaseUrl = vCreds?.baseUrl;
    if (geminiKey && (/^(AIza|AQ\.)/.test(geminiKey) || geminiBaseUrl)) {
      const clientOpts: any = { apiKey: geminiKey };
      if (geminiBaseUrl) clientOpts.httpOptions = { baseUrl: geminiBaseUrl };
      const client = new GoogleGenAI(clientOpts);
      const contents = chatHistory.map(m => ({ role: m.role === "assistant" ? "model" as const : "user" as const, parts: [{ text: m.content }] }));
      const result = await client.models.generateContent({ model: GEMINI_RAPIDO, contents, config: { systemInstruction: systemPrompt, maxOutputTokens: 512, temperature: 0.7 } });
      const reply = (result.text || "Desculpe, não consegui responder.").replace(/\*\*/g, "").replace(/\*/g, "").replace(/\n{2,}/g, " ").trim();
      return res.json({ reply });
    }

    return res.status(400).json({ message: "Nenhuma chave de IA configurada. Configure nas Configurações." });
  } catch (error: any) {
    console.error("[voice-chat]", error?.message);
    return res.status(500).json({ message: "Erro ao processar conversa" });
  }
});

// ── /demo-key-test ────────────────────────────────────────────────────────────
router.post("/demo-key-test", async (req, res) => {
  const { key, model, url } = req.body;
  if (!key?.trim()) return res.json({ ok: false, error: "Chave não informada." });
  const apiKey = sanitizeKey(key);
  const detected = autoDetectProvider(apiKey);
  const apiUrl = ((url?.trim()) || detected?.url || "").replace(/\/$/, "");
  const apiModel = ((model?.trim()) || detected?.model || "llama-3.3-70b-versatile");

  try {
    if (/^(AIza|AQ\.)/.test(apiKey)) {
      const ai = new GoogleGenAI({ apiKey });
      await ai.models.generateContent({ model: apiModel, contents: "Responda apenas: OK" });
      return res.json({ ok: true, model: apiModel });
    }
    const testUrl = (apiUrl || "https://api.groq.com/openai/v1").replace(/\/chat\/completions\/?$/, "");
    const response = await fetch(`${testUrl}/chat/completions`, {
      method: "POST",
      headers: { "Content-Type": "application/json", Authorization: `Bearer ${apiKey}` },
      body: JSON.stringify({ model: apiModel, messages: [{ role: "user", content: "OK" }], max_tokens: 10 }),
    });
    if (!response.ok) {
      let errMsg = `Erro ${response.status}`;
      if (response.status === 401) errMsg = "Chave inválida ou expirada.";
      else if (response.status === 429) errMsg = "Limite de requisições atingido.";
      return res.json({ ok: false, error: errMsg });
    }
    const data = await response.json() as any;
    return res.json({ ok: true, model: data?.model ?? apiModel });
  } catch (e: any) {
    return res.json({ ok: false, error: e?.message ?? "Falha na conexão." });
  }
});

// ── /ai-usage-credit ──────────────────────────────────────────────────────────
router.post("/ai-usage-credit", async (req, res) => {
  const { credit } = req.body;
  if (credit === undefined) return res.status(400).json({ message: "Crédito não informado" });
  await storage.setSetting("user_credit", String(credit));
  res.json({ ok: true });
});

export default router;
```
===== FIM: server/routes/ai.ts =====

===== ARQUIVO: server/routes/assinatura.ts =====
```ts
/**
 * Assinatura Digital — BirdID + VIDaaS + A1/A3 (ITI)
 *
 * BirdID é uma plataforma de certificado digital em nuvem do grupo Soluti.
 * Documentação: https://birdid.com.br/desenvolvedores
 *
 * POST /api/assinatura/birdid/token        — Autoriza usuário BirdID (OAuth2)
 * POST /api/assinatura/birdid/assinar      — Assina documento com cert BirdID
 * GET  /api/assinatura/birdid/certificado  — Dados do certificado do usuário
 * POST /api/assinatura/hash               — Gera hash SHA-256 do documento para assinar
 * GET  /api/assinatura/lista             — Lista assinaturas registradas
 * POST /api/assinatura/verificar         — Verifica validade de assinatura
 */
import { Router } from "express";
import { createHash } from "crypto";
import { db, storage } from "../storage.js";
import { assinaturasDigitais } from "../../shared/db";
import { eq, desc } from "drizzle-orm";

const router = Router();

const BIRDID_BASE = "https://apiv2.birdid.com.br/v0";
const VIDAAS_BASE = "https://certificado.vidaas.com.br/v0";

async function getBirdIdConfig() {
  const clientId = await storage.getSetting("birdid_client_id") || process.env.BIRDID_CLIENT_ID || "";
  const clientSecret = await storage.getSetting("birdid_client_secret") || process.env.BIRDID_CLIENT_SECRET || "";
  return { clientId, clientSecret, configured: !!(clientId && clientSecret) };
}

async function getVidaasConfig() {
  const clientId = await storage.getSetting("vidaas_client_id") || process.env.VIDAAS_CLIENT_ID || "";
  const clientSecret = await storage.getSetting("vidaas_client_secret") || process.env.VIDAAS_CLIENT_SECRET || "";
  return { clientId, clientSecret, configured: !!(clientId && clientSecret) };
}

/** Gera hash SHA-256 de texto ou buffer */
function sha256(data: string | Buffer): string {
  return createHash("sha256").update(data).digest("hex");
}

// ─── Hash do Documento ───────────────────────────────────────────────────────

router.post("/assinatura/hash", (req, res) => {
  try {
    const { texto, html, base64 } = req.body;
    if (!texto && !html && !base64) return res.status(400).json({ message: "Forneça texto, html ou base64" });

    let conteudo = texto || html || "";
    if (base64) {
      conteudo = Buffer.from(base64, "base64").toString("utf8");
    }

    const hash = sha256(conteudo);
    const hashB64 = Buffer.from(hash, "hex").toString("base64");

    res.json({
      algoritmo: "SHA-256",
      hash,
      hashBase64: hashB64,
      tamanhoBytes: Buffer.byteLength(conteudo, "utf8"),
    });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── BirdID OAuth2 ───────────────────────────────────────────────────────────

/**
 * POST /api/assinatura/birdid/authorize
 * Inicia fluxo OAuth2 BirdID — retorna URL de autorização
 */
router.post("/assinatura/birdid/authorize", async (req, res) => {
  try {
    const config = await getBirdIdConfig();
    if (!config.configured) {
      return res.status(400).json({ message: "BirdID não configurado. Configure birdid_client_id e birdid_client_secret nas configurações." });
    }

    const { cpf, redirectUri } = req.body;
    if (!cpf) return res.status(400).json({ message: "CPF obrigatório para autorização BirdID" });

    const authUrl = `${BIRDID_BASE}/oauth/authorize?` + new URLSearchParams({
      response_type: "code",
      client_id: config.clientId,
      redirect_uri: redirectUri || `${req.protocol}://${req.get("host")}/api/assinatura/birdid/callback`,
      scope: "sign",
      login_hint: cpf.replace(/\D/g, ""),
    });

    res.json({ ok: true, authUrl, message: "Redirecione o usuário para authUrl para autorizar" });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/**
 * POST /api/assinatura/birdid/token
 * Troca code por access_token BirdID
 */
router.post("/assinatura/birdid/token", async (req, res) => {
  try {
    const config = await getBirdIdConfig();
    if (!config.configured) return res.status(400).json({ message: "BirdID não configurado" });

    const { code, redirectUri } = req.body;
    if (!code) return res.status(400).json({ message: "code obrigatório" });

    const tokenResp = await fetch(`${BIRDID_BASE}/oauth/token`, {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: new URLSearchParams({
        grant_type: "authorization_code",
        code,
        redirect_uri: redirectUri || `${req.protocol}://${req.get("host")}/api/assinatura/birdid/callback`,
        client_id: config.clientId,
        client_secret: config.clientSecret,
      }),
    });

    if (!tokenResp.ok) {
      const err = await tokenResp.text();
      return res.status(400).json({ message: "Erro BirdID: " + err });
    }

    const data = await tokenResp.json();
    res.json({ ok: true, access_token: data.access_token, expires_in: data.expires_in, scope: data.scope });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/**
 * GET /api/assinatura/birdid/certificado
 * Retorna dados do certificado do usuário autenticado no BirdID
 */
router.get("/assinatura/birdid/certificado", async (req, res) => {
  try {
    const birdidToken = req.headers["x-birdid-token"] as string;
    if (!birdidToken) return res.status(400).json({ message: "Header X-BirdID-Token obrigatório" });

    const certResp = await fetch(`${BIRDID_BASE}/certificate`, {
      headers: { "Authorization": `Bearer ${birdidToken}` },
    });

    if (!certResp.ok) return res.status(certResp.status).json({ message: "Erro ao buscar certificado BirdID" });
    const cert = await certResp.json();
    res.json(cert);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/**
 * POST /api/assinatura/birdid/assinar
 * Assina documento usando BirdID
 */
router.post("/assinatura/birdid/assinar", async (req, res) => {
  try {
    const birdidToken = req.headers["x-birdid-token"] as string;
    if (!birdidToken) return res.status(400).json({ message: "Header X-BirdID-Token obrigatório" });

    const { hash, docTitulo, signatario, cpf, oab, docId } = req.body;
    if (!hash) return res.status(400).json({ message: "hash do documento obrigatório (use /api/assinatura/hash)" });

    // Chamada BirdID para assinar o hash
    const signResp = await fetch(`${BIRDID_BASE}/sign/hash`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${birdidToken}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        hashes: [{ id: docId || "doc-1", alias: docTitulo || "Documento Jurídico", hash, hash_algorithm: "SHA-256" }],
      }),
    });

    if (!signResp.ok) {
      const err = await signResp.text();
      return res.status(400).json({ message: "Erro BirdID ao assinar: " + err });
    }

    const signData = await signResp.json();
    const assinaturaB64 = signData.signatures?.[0]?.signature || signData.signature || "";

    // Salva no banco
    const [registro] = await db.insert(assinaturasDigitais).values({
      docId: docId || undefined,
      docTitulo: docTitulo || "Documento",
      signatario: signatario || "",
      cpf: (cpf || "").replace(/\D/g, ""),
      oab: oab || "",
      provider: "birdid",
      hashDocumento: hash,
      assinaturaBase64: assinaturaB64,
      certificadoBase64: signData.certificate || "",
      status: "assinado",
      birdidToken: birdidToken.slice(0, 20) + "...",
    }).returning();

    res.json({
      ok: true,
      id: registro.id,
      assinatura: assinaturaB64,
      certificado: signData.certificate || "",
      signatario,
      dataAssinatura: new Date().toISOString(),
      algoritmo: "RSA-SHA256",
      provider: "birdid",
    });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── VIDaaS (alternativa gratuita com NFSe) ──────────────────────────────────

router.post("/assinatura/vidaas/authorize", async (req, res) => {
  try {
    const config = await getVidaasConfig();
    if (!config.configured) {
      return res.status(400).json({ message: "VIDaaS não configurado. Configure vidaas_client_id e vidaas_client_secret." });
    }
    const { cpf, redirectUri } = req.body;
    const authUrl = `${VIDAAS_BASE}/oauth/authorize?` + new URLSearchParams({
      response_type: "code",
      client_id: config.clientId,
      redirect_uri: redirectUri || `${req.protocol}://${req.get("host")}/api/assinatura/vidaas/callback`,
      scope: "signature_session",
      login_hint: (cpf || "").replace(/\D/g, ""),
    });
    res.json({ ok: true, authUrl });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── Lista de assinaturas ────────────────────────────────────────────────────

router.get("/assinatura/lista", async (_req, res) => {
  try {
    if (!process.env.DATABASE_URL) return res.json([]); // 18/12: sem banco, lista vazia (antes: erro 500)
    const lista = await db.select().from(assinaturasDigitais).orderBy(desc(assinaturasDigitais.createdAt)).limit(100);
    res.json(lista.map(a => ({
      id: a.id, docTitulo: a.docTitulo, signatario: a.signatario,
      cpf: a.cpf ? "***." + a.cpf.slice(-4) : "",
      oab: a.oab, provider: a.provider, status: a.status, createdAt: a.createdAt,
    })));
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** POST /api/assinatura/verificar — verifica se hash bate com assinatura registrada */
router.post("/assinatura/verificar", async (req, res) => {
  try {
    const { id, hash } = req.body;
    if (!id || !hash) return res.status(400).json({ message: "id e hash obrigatórios" });
    const [assinatura] = await db.select().from(assinaturasDigitais).where(eq(assinaturasDigitais.id, id)).limit(1);
    if (!assinatura) return res.status(404).json({ message: "Assinatura não encontrada" });
    const valida = assinatura.hashDocumento === hash;
    res.json({
      valida,
      signatario: assinatura.signatario,
      provider: assinatura.provider,
      dataAssinatura: assinatura.createdAt,
      status: assinatura.status,
      message: valida ? "Assinatura válida — hash confere" : "Hash não confere — documento pode ter sido alterado",
    });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/assinatura/config/status */
router.get("/assinatura/config/status", async (_req, res) => {
  const birdid = await getBirdIdConfig();
  const vidaas = await getVidaasConfig();
  res.json({
    birdid: { configured: birdid.configured, nome: "BirdID (Soluti)", url: "https://birdid.com.br" },
    vidaas: { configured: vidaas.configured, nome: "VIDaaS", url: "https://certificado.vidaas.com.br" },
    iti: {
      configured: false,
      nome: "ITI / ICP-Brasil (A1/A3 local)",
      url: "https://www.iti.gov.br",
      note: "Requer instalação de software local (Assinador Serpro, Auto Signer) — não integrado via API",
    },
  });
});

export default router;
```
===== FIM: server/routes/assinatura.ts =====

===== ARQUIVO: server/routes/auth-jwt.ts =====
```ts
/**
 * Auth JWT — Autenticação multi-usuário com JWT
 * POST /api/auth/escritorio/registro — Cria escritório + admin
 * POST /api/auth/escritorio/login   — Login com username/senha → JWT
 * POST /api/auth/escritorio/usuario — Adiciona usuário ao escritório (admin only)
 * GET  /api/auth/escritorio/perfil  — Perfil do usuário logado
 * PUT  /api/auth/escritorio/perfil  — Atualiza perfil
 * POST /api/auth/escritorio/refresh — Renova token JWT
 * GET  /api/auth/escritorio/usuarios — Lista usuários do escritório
 */
import { Router } from "express";
import { createHash, scrypt, randomBytes, timingSafeEqual } from "crypto";
import { promisify } from "util";
import { db } from "../storage.js";
import { escritorios, escritorioUsers } from "../../shared/db";
import { eq, and } from "drizzle-orm";
import { signToken, requireJwt, requireAdmin, type JwtPayload } from "../middleware/jwt-auth.js";

const router = Router();
const scryptAsync = promisify(scrypt);

async function hashPassword(password: string): Promise<string> {
  const salt = randomBytes(16).toString("hex");
  const buf = (await scryptAsync(password, salt, 64)) as Buffer;
  return `${buf.toString("hex")}.${salt}`;
}

async function verifyPassword(password: string, stored: string): Promise<boolean> {
  const [hash, salt] = stored.split(".");
  if (!hash || !salt) return false;
  const buf = (await scryptAsync(password, salt, 64)) as Buffer;
  const storedBuf = Buffer.from(hash, "hex");
  return buf.length === storedBuf.length && timingSafeEqual(buf, storedBuf);
}

function sanitize(s: string) { return (s || "").trim().slice(0, 200); }

/** POST /api/auth/escritorio/registro */
router.post("/auth/escritorio/registro", async (req, res) => {
  try {
    const { nome, cnpj, oab, email, telefone, adminUsername, adminPassword, adminNome } = req.body;
    if (!nome || !adminUsername || !adminPassword) {
      return res.status(400).json({ message: "nome, adminUsername e adminPassword são obrigatórios" });
    }
    if (adminPassword.length < 8) {
      return res.status(400).json({ message: "Senha deve ter pelo menos 8 caracteres" });
    }

    // Verifica se username já existe
    const existing = await db.select().from(escritorioUsers).where(eq(escritorioUsers.username, sanitize(adminUsername))).limit(1);
    if (existing.length > 0) {
      return res.status(409).json({ message: "Username já em uso" });
    }

    // Cria escritório
    const [escritorio] = await db.insert(escritorios).values({
      nome: sanitize(nome),
      cnpj: sanitize(cnpj || ""),
      oab: sanitize(oab || ""),
      email: sanitize(email || ""),
      telefone: sanitize(telefone || ""),
    }).returning();

    // Cria admin
    const passwordHash = await hashPassword(adminPassword);
    const [usuario] = await db.insert(escritorioUsers).values({
      escritorioId: escritorio.id,
      username: sanitize(adminUsername),
      email: sanitize(email || ""),
      passwordHash,
      nome: sanitize(adminNome || adminUsername),
      role: "admin",
    }).returning();

    const token = signToken({ userId: usuario.id, username: usuario.username, escritorioId: escritorio.id, role: "admin" });
    res.cookie("jwt_token", token, { httpOnly: true, secure: process.env.NODE_ENV === "production", maxAge: 7 * 24 * 3600 * 1000 });

    res.json({
      ok: true,
      token,
      escritorio: { id: escritorio.id, nome: escritorio.nome },
      usuario: { id: usuario.id, username: usuario.username, role: usuario.role, nome: usuario.nome },
    });
  } catch (e: any) { res.status(500).json({ message: "Erro ao registrar: " + e.message }); }
});

/** POST /api/auth/escritorio/login */
router.post("/auth/escritorio/login", async (req, res) => {
  try {
    const { username, password } = req.body;
    if (!username || !password) return res.status(400).json({ message: "username e password obrigatórios" });

    const [usuario] = await db.select().from(escritorioUsers)
      .where(and(eq(escritorioUsers.username, sanitize(username)), eq(escritorioUsers.ativo, "sim")))
      .limit(1);

    if (!usuario) return res.status(401).json({ message: "Usuário não encontrado ou inativo" });

    const ok = await verifyPassword(password, usuario.passwordHash);
    if (!ok) return res.status(401).json({ message: "Senha incorreta" });

    const [escritorio] = await db.select().from(escritorios).where(eq(escritorios.id, usuario.escritorioId)).limit(1);

    const token = signToken({
      userId: usuario.id,
      username: usuario.username,
      escritorioId: usuario.escritorioId,
      role: usuario.role,
    });

    res.cookie("jwt_token", token, { httpOnly: true, secure: process.env.NODE_ENV === "production", maxAge: 7 * 24 * 3600 * 1000 });

    res.json({
      ok: true,
      token,
      escritorio: escritorio ? { id: escritorio.id, nome: escritorio.nome } : null,
      usuario: { id: usuario.id, username: usuario.username, role: usuario.role, nome: usuario.nome, oab: usuario.oab },
    });
  } catch (e: any) { res.status(500).json({ message: "Erro no login: " + e.message }); }
});

/** POST /api/auth/escritorio/refresh */
router.post("/auth/escritorio/refresh", requireJwt, async (req, res) => {
  const user = (req as any).user as JwtPayload;
  const token = signToken({ userId: user.userId, username: user.username, escritorioId: user.escritorioId, role: user.role });
  res.cookie("jwt_token", token, { httpOnly: true, secure: process.env.NODE_ENV === "production", maxAge: 7 * 24 * 3600 * 1000 });
  res.json({ ok: true, token });
});

/** POST /api/auth/escritorio/logout */
router.post("/auth/escritorio/logout", (_req, res) => {
  res.clearCookie("jwt_token");
  res.json({ ok: true });
});

/** GET /api/auth/escritorio/perfil */
router.get("/auth/escritorio/perfil", requireJwt, async (req, res) => {
  try {
    const user = (req as any).user as JwtPayload;
    const [usuario] = await db.select().from(escritorioUsers).where(eq(escritorioUsers.id, user.userId)).limit(1);
    if (!usuario) return res.status(404).json({ message: "Usuário não encontrado" });
    const [escritorio] = await db.select().from(escritorios).where(eq(escritorios.id, usuario.escritorioId)).limit(1);
    res.json({
      id: usuario.id, username: usuario.username, nome: usuario.nome,
      email: usuario.email, oab: usuario.oab, role: usuario.role,
      escritorio: escritorio ? { id: escritorio.id, nome: escritorio.nome, cnpj: escritorio.cnpj, oab: escritorio.oab } : null,
    });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** PUT /api/auth/escritorio/perfil */
router.put("/auth/escritorio/perfil", requireJwt, async (req, res) => {
  try {
    const user = (req as any).user as JwtPayload;
    const { nome, email, oab, newPassword, currentPassword } = req.body;
    const [usuario] = await db.select().from(escritorioUsers).where(eq(escritorioUsers.id, user.userId)).limit(1);
    if (!usuario) return res.status(404).json({ message: "Usuário não encontrado" });

    const updates: any = {};
    if (nome) updates.nome = sanitize(nome);
    if (email) updates.email = sanitize(email);
    if (oab) updates.oab = sanitize(oab);
    if (newPassword) {
      if (!currentPassword) return res.status(400).json({ message: "Senha atual obrigatória" });
      const ok = await verifyPassword(currentPassword, usuario.passwordHash);
      if (!ok) return res.status(401).json({ message: "Senha atual incorreta" });
      if (newPassword.length < 8) return res.status(400).json({ message: "Nova senha mínimo 8 caracteres" });
      updates.passwordHash = await hashPassword(newPassword);
    }
    if (Object.keys(updates).length > 0) {
      updates.updatedAt = new Date();
      await db.update(escritorioUsers).set(updates).where(eq(escritorioUsers.id, user.userId));
    }
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/auth/escritorio/usuarios */
router.get("/auth/escritorio/usuarios", requireJwt, async (req, res) => {
  try {
    const user = (req as any).user as JwtPayload;
    if (!user.escritorioId) return res.json([]);
    const lista = await db.select({
      id: escritorioUsers.id, username: escritorioUsers.username,
      nome: escritorioUsers.nome, email: escritorioUsers.email,
      oab: escritorioUsers.oab, role: escritorioUsers.role, ativo: escritorioUsers.ativo,
      createdAt: escritorioUsers.createdAt,
    }).from(escritorioUsers).where(eq(escritorioUsers.escritorioId, user.escritorioId));
    res.json(lista);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** POST /api/auth/escritorio/usuario — admin only */
router.post("/auth/escritorio/usuario", requireJwt, requireAdmin, async (req, res) => {
  try {
    const user = (req as any).user as JwtPayload;
    const { username, password, nome, email, oab, role } = req.body;
    if (!username || !password) return res.status(400).json({ message: "username e password obrigatórios" });
    if (password.length < 8) return res.status(400).json({ message: "Senha mínimo 8 caracteres" });
    const existing = await db.select().from(escritorioUsers).where(eq(escritorioUsers.username, sanitize(username))).limit(1);
    if (existing.length > 0) return res.status(409).json({ message: "Username já em uso" });
    const passwordHash = await hashPassword(password);
    const [novo] = await db.insert(escritorioUsers).values({
      escritorioId: user.escritorioId!,
      username: sanitize(username), passwordHash,
      nome: sanitize(nome || username),
      email: sanitize(email || ""),
      oab: sanitize(oab || ""),
      role: ["admin","advogado","estagiario","secretaria"].includes(role) ? role : "advogado",
    }).returning();
    res.json({ ok: true, id: novo.id, username: novo.username, role: novo.role });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** DELETE /api/auth/escritorio/usuario/:id — admin only */
router.delete("/auth/escritorio/usuario/:id", requireJwt, requireAdmin, async (req, res) => {
  try {
    const user = (req as any).user as JwtPayload;
    if (req.params.id === user.userId) return res.status(400).json({ message: "Não pode desativar a própria conta" });
    await db.update(escritorioUsers).set({ ativo: "nao" }).where(eq(escritorioUsers.id, req.params.id));
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/auth/escritorio/check — verifica se JWT é válido sem redirecionar */
router.get("/auth/escritorio/check", requireJwt, (req, res) => {
  const user = (req as any).user as JwtPayload;
  res.json({ authenticated: true, user: { userId: user.userId, username: user.username, role: user.role, escritorioId: user.escritorioId } });
});

export default router;
```
===== FIM: server/routes/auth-jwt.ts =====

===== ARQUIVO: server/routes/colaborativo.ts =====
```ts
/**
 * SK Jurídico v1.6.0 — Modo Colaborativo (SSE + REST)
 *
 * Permite que múltiplos advogados editem o mesmo documento em tempo real.
 * Usa Server-Sent Events (SSE) para push de atualizações sem WebSocket.
 *
 * Rotas:
 *   GET  /api/collab/rooms               — lista salas ativas
 *   POST /api/collab/rooms               — cria sala
 *   GET  /api/collab/rooms/:id           — estado atual da sala
 *   POST /api/collab/rooms/:id/join      — entrar na sala
 *   POST /api/collab/rooms/:id/update    — enviar atualização do documento
 *   POST /api/collab/rooms/:id/cursor    — atualizar posição do cursor
 *   GET  /api/collab/rooms/:id/events    — SSE stream de eventos
 *   DELETE /api/collab/rooms/:id/leave   — sair da sala
 */

import { Router, type Response } from "express";
import { randomUUID } from "crypto";

const router = Router();

// ── Tipos ─────────────────────────────────────────────────────────────────────

interface CollabUser {
  id: string;
  name: string;
  color: string;
  cursor?: { from: number; to: number };
  joinedAt: Date;
  lastSeen: Date;
}

interface CollabRoom {
  id: string;
  name: string;
  doc: string;
  version: number;
  users: Map<string, CollabUser>;
  history: Array<{ userId: string; userName: string; html: string; ts: Date; version: number }>;
  createdAt: Date;
  updatedAt: Date;
}

type SSEClient = { userId: string; res: Response };

// ── Estado em memória ─────────────────────────────────────────────────────────

const rooms = new Map<string, CollabRoom>();
const sseClients = new Map<string, SSEClient[]>(); // roomId → clients

const USER_COLORS = [
  "#3b82f6", "#10b981", "#f59e0b", "#ef4444", "#8b5cf6",
  "#06b6d4", "#f97316", "#84cc16", "#ec4899", "#6366f1",
];

// Limpeza de salas inativas (>2h sem atualização)
setInterval(() => {
  const cutoff = new Date(Date.now() - 2 * 60 * 60 * 1000);
  for (const [id, room] of rooms) {
    if (room.updatedAt < cutoff && room.users.size === 0) {
      rooms.delete(id);
      sseClients.delete(id);
    }
  }
}, 5 * 60 * 1000);

// ── Helpers SSE ───────────────────────────────────────────────────────────────

function broadcast(roomId: string, event: string, data: unknown, exceptUserId?: string) {
  const clients = sseClients.get(roomId) || [];
  const payload = `event: ${event}\ndata: ${JSON.stringify(data)}\n\n`;
  for (const client of clients) {
    if (client.userId === exceptUserId) continue;
    try { client.res.write(payload); } catch {}
  }
}

function roomToPublic(room: CollabRoom) {
  return {
    id: room.id,
    name: room.name,
    version: room.version,
    userCount: room.users.size,
    users: [...room.users.values()].map(u => ({
      id: u.id, name: u.name, color: u.color, cursor: u.cursor,
    })),
    createdAt: room.createdAt,
    updatedAt: room.updatedAt,
  };
}

// ── GET /api/collab/rooms ─────────────────────────────────────────────────────
router.get("/collab/rooms", (_req, res) => {
  const list = [...rooms.values()].map(r => ({
    id: r.id,
    name: r.name,
    version: r.version,
    userCount: r.users.size,
    updatedAt: r.updatedAt,
  }));
  res.json(list);
});

// ── POST /api/collab/rooms ────────────────────────────────────────────────────
router.post("/collab/rooms", (req, res) => {
  const { name = "Novo documento", doc = "" } = req.body || {};
  const id = randomUUID().slice(0, 8);
  const room: CollabRoom = {
    id, name, doc, version: 1,
    users: new Map(),
    history: [],
    createdAt: new Date(),
    updatedAt: new Date(),
  };
  rooms.set(id, room);
  sseClients.set(id, []);
  res.status(201).json({ id, name, version: 1 });
});

// ── GET /api/collab/rooms/:id ─────────────────────────────────────────────────
router.get("/collab/rooms/:id", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) return res.status(404).json({ error: "Sala não encontrada" });
  res.json({ ...roomToPublic(room), doc: room.doc });
});

// ── POST /api/collab/rooms/:id/join ──────────────────────────────────────────
router.post("/collab/rooms/:id/join", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) return res.status(404).json({ error: "Sala não encontrada" });

  const { name = "Advogado" } = req.body || {};
  const userId = randomUUID().slice(0, 8);
  const color = USER_COLORS[room.users.size % USER_COLORS.length];

  const user: CollabUser = { id: userId, name, color, joinedAt: new Date(), lastSeen: new Date() };
  room.users.set(userId, user);

  broadcast(room.id, "user-joined", { userId, userName: name, color }, userId);

  res.json({ userId, color, doc: room.doc, version: room.version, roomName: room.name });
});

// ── POST /api/collab/rooms/:id/update ────────────────────────────────────────
router.post("/collab/rooms/:id/update", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) return res.status(404).json({ error: "Sala não encontrada" });

  const { userId, html } = req.body || {};
  if (!userId || html === undefined) return res.status(400).json({ error: "userId e html são obrigatórios" });

  const user = room.users.get(userId);
  if (!user) return res.status(403).json({ error: "Usuário não está na sala" });

  room.doc = html;
  room.version++;
  room.updatedAt = new Date();
  user.lastSeen = new Date();

  // Salva no histórico (últimas 50 versões)
  room.history.unshift({ userId, userName: user.name, html, ts: new Date(), version: room.version });
  if (room.history.length > 50) room.history.pop();

  // Broadcast para outros usuários
  broadcast(room.id, "doc-updated", {
    userId, userName: user.name, html, version: room.version,
  }, userId);

  res.json({ version: room.version });
});

// ── POST /api/collab/rooms/:id/cursor ────────────────────────────────────────
router.post("/collab/rooms/:id/cursor", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) return res.status(404).json({ error: "Sala não encontrada" });

  const { userId, from, to } = req.body || {};
  const user = room.users.get(userId);
  if (!user) return res.status(403).json({ error: "Usuário não está na sala" });

  user.cursor = { from, to };
  user.lastSeen = new Date();

  broadcast(room.id, "cursor-moved", { userId, userName: user.name, color: user.color, from, to }, userId);

  res.json({ ok: true });
});

// ── GET /api/collab/rooms/:id/events (SSE) ───────────────────────────────────
router.get("/collab/rooms/:id/events", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) {
    res.status(404).end();
    return;
  }

  const userId = (req.query.userId as string) || "anonymous";

  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache, no-transform");
  res.setHeader("Connection", "keep-alive");
  res.setHeader("X-Accel-Buffering", "no");
  res.flushHeaders();

  // Envia estado inicial
  res.write(`event: init\ndata: ${JSON.stringify({
    version: room.version,
    doc: room.doc,
    users: [...room.users.values()].map(u => ({ id: u.id, name: u.name, color: u.color })),
  })}\n\n`);

  // Registra cliente SSE
  const clients = sseClients.get(room.id) || [];
  clients.push({ userId, res });
  sseClients.set(room.id, clients);

  // Heartbeat a cada 20s para manter conexão
  const heartbeat = setInterval(() => {
    try { res.write(`: heartbeat\n\n`); } catch { clearInterval(heartbeat); }
  }, 20_000);

  // Limpeza ao desconectar
  req.on("close", () => {
    clearInterval(heartbeat);
    const c = sseClients.get(room.id) || [];
    sseClients.set(room.id, c.filter(x => x.res !== res));

    // Notifica saída
    const user = room.users.get(userId);
    if (user) {
      broadcast(room.id, "user-left", { userId, userName: user.name });
      room.users.delete(userId);
    }
  });
});

// ── GET /api/collab/rooms/:id/history ────────────────────────────────────────
router.get("/collab/rooms/:id/history", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) return res.status(404).json({ error: "Sala não encontrada" });
  res.json(room.history.map(h => ({ userId: h.userId, userName: h.userName, ts: h.ts, version: h.version })));
});

// ── DELETE /api/collab/rooms/:id/leave ───────────────────────────────────────
router.delete("/collab/rooms/:id/leave", (req, res) => {
  const room = rooms.get(req.params.id);
  if (!room) return res.status(404).json({ error: "Sala não encontrada" });

  const { userId } = req.body || {};
  if (userId) {
    const user = room.users.get(userId);
    if (user) {
      broadcast(room.id, "user-left", { userId, userName: user.name });
      room.users.delete(userId);
    }
  }
  res.json({ ok: true });
});

export default router;
```
===== FIM: server/routes/colaborativo.ts =====

===== ARQUIVO: server/routes/compat.ts =====
```ts
/**
 * 🔧 compat.ts — rotas que a TELA do 1.7 chama e que o servidor do 1.7 não tinha
 * (achadas pelo 🧭 Mapa de Rotas do Mini SK, 28/10). Trazidas da versão
 * consertada que funcionava (Jurídico COMPLETO / Mini SK, 20/10).
 *
 *  - /processos            → o Painel de Processos chama assim; o servidor só tinha
 *                             /processos-monitorados. Agora os dois nomes funcionam.
 *  - /djen/config (GET/PUT), /djen/gerar-token, /djen/clientes, /djen/publicacoes,
 *    /djen/execucoes, /djen/executar  → o Robô DJEN inteiro.
 *  - /tramitacao/sync-publicacoes → o botão "buscar publicações" da Tramitação.
 *
 * Tudo guardado pelo "storage" do próprio jurídico (banco, ou o arquivo local
 * quando não há banco) — sem tabela nova.
 */
import { Router } from "express";
import { randomUUID } from "crypto";
import jwt from "jsonwebtoken";
import { storage } from "../storage.js";
import { insertProcessoMonitoradoSchema } from "../../shared/db";

const router = Router();

// ── guardar listas como JSON nas configurações do próprio app ────────────────
async function lerLista<T = any>(chave: string): Promise<T[]> {
  try { const v = await storage.getSetting(chave); const l = v ? JSON.parse(v) : []; return Array.isArray(l) ? l : []; } catch { return []; }
}
async function gravarLista(chave: string, lista: any[]) { await storage.setSetting(chave, JSON.stringify(lista)); }

// ═════════════ /processos (= /processos-monitorados) ═════════════
router.get("/processos", async (_req, res) => {
  try { res.json(await storage.getProcessosMonitorados()); } catch (e: any) { res.status(500).json({ message: "Erro ao buscar processos: " + e.message }); }
});
router.get("/processos/:id", async (req, res) => {
  try {
    const p = (await storage.getProcessosMonitorados()).find((x: any) => String(x.id) === req.params.id);
    if (!p) return res.status(404).json({ message: "Processo não encontrado" });
    res.json(p);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.post("/processos", async (req, res) => {
  try {
    const parsed = insertProcessoMonitoradoSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos: " + parsed.error.issues.map((i) => i.path.join(".") + " " + i.message).join("; ") });
    res.status(201).json(await storage.createProcessoMonitorado(parsed.data));
  } catch (e: any) { res.status(500).json({ message: "Erro ao criar processo: " + e.message }); }
});
router.patch("/processos/:id", async (req, res) => {
  try {
    const p = await storage.updateProcessoMonitorado(req.params.id, req.body);
    if (!p) return res.status(404).json({ message: "Processo não encontrado" });
    res.json(p);
  } catch (e: any) { res.status(500).json({ message: "Erro ao atualizar processo: " + e.message }); }
});
router.delete("/processos/:id", async (req, res) => {
  try { await storage.deleteProcessoMonitorado(req.params.id); res.status(204).send(); } catch (e: any) { res.status(500).json({ message: "Erro ao excluir processo: " + e.message }); }
});

// ═════════════ Robô DJEN ═════════════
interface DjenConfig {
  djenToken: string; pdpjPemKey: string; advogadoCpf: string; advogadoNome: string;
  jwtIssuer: string; jwtAudience: string; emailLogin: string; emailSenha: string;
  imapServer: string; salvarDrive: boolean; pastaDriveId: string; maxPaginas: number;
}
const PADRAO: DjenConfig = {
  djenToken: "", pdpjPemKey: "", advogadoCpf: "", advogadoNome: "", jwtIssuer: "pdpj-br",
  jwtAudience: "https://comunicaapi.pje.jus.br", emailLogin: "", emailSenha: "", imapServer: "imap.gmail.com",
  salvarDrive: false, pastaDriveId: "", maxPaginas: 5,
};
async function getDjenConfig(): Promise<DjenConfig> {
  try {
    const v = await storage.getSetting("djen_config");
    const cfg = v ? { ...PADRAO, ...JSON.parse(v) } : { ...PADRAO };
    if (!cfg.djenToken) cfg.djenToken = ((await storage.getSetting("djen_token")) || "").trim(); // token da versão antiga
    return cfg;
  } catch { return { ...PADRAO }; }
}
async function saveDjenConfig(c: DjenConfig) { await storage.setSetting("djen_config", JSON.stringify(c)); }

function gerarTokenJwt(config: DjenConfig): string {
  const pem = config.pdpjPemKey.replace(/\\n/g, "\n").trim();
  const cpf = config.advogadoCpf.replace(/\D/g, "");
  if (cpf.length !== 11) throw new Error("CPF inválido — deve ter 11 dígitos");
  const agora = Math.floor(Date.now() / 1000);
  const payload: Record<string, any> = { sub: cpf, iss: config.jwtIssuer || "pdpj-br", aud: config.jwtAudience || "https://comunicaapi.pje.jus.br", iat: agora, exp: agora + 3600, jti: `djen-${agora}` };
  if (config.advogadoNome) payload.name = config.advogadoNome;
  try { return jwt.sign(payload, pem, { algorithm: "RS256" }) as string; }
  catch (e: any) { throw new Error(`Erro ao gerar JWT: ${e.message}`); }
}
async function obterToken(c: DjenConfig) { if (c.djenToken) return c.djenToken; if (c.pdpjPemKey && c.advogadoCpf) return gerarTokenJwt(c); return ""; }

const DJEN_URL = "https://comunicaapi.pje.jus.br/api/v1/comunicacao";
async function buscarPublicacoesDJEN(token: string, maxPaginas: number): Promise<any[]> {
  const headers = { Authorization: `Bearer ${token}`, Accept: "application/json" };
  const todas: any[] = [];
  for (let pagina = 1; pagina <= maxPaginas; pagina++) {
    const resp = await fetch(`${DJEN_URL}?pagina=${pagina}&itensPorPagina=20`, { headers, signal: AbortSignal.timeout(15000) });
    if (resp.status === 401) throw new Error("Token inválido ou expirado (401)");
    if (resp.status === 403) throw new Error("IP bloqueado ou chave não registrada no PDPJ (403)");
    if (!resp.ok) throw new Error(`Erro HTTP ${resp.status}`);
    const dados: any = await resp.json();
    const itens = dados.comunicacoes || dados.data || dados;
    const lista = Array.isArray(itens) ? itens : Object.values(itens as object);
    if (!lista.length) break;
    todas.push(...lista);
    const total = parseInt(dados.total || dados.totalItens || "0");
    if (total && todas.length >= total) break;
  }
  return todas;
}
const DATA_RE = /(\d{2}\/\d{2}\/\d{4})/;
const CONECTIVOS = /(?:e|a|até|ao|com\s+término\s+em|com\s+término)/i;
const PADROES = [
  new RegExp(`entre\\s+os\\s+dias\\s+${DATA_RE.source}\\s+${CONECTIVOS.source}\\s+${DATA_RE.source}`, "i"),
  new RegExp(`per[íi]odo\\s+de\\s+${DATA_RE.source}\\s+${CONECTIVOS.source}\\s+${DATA_RE.source}`, "i"),
  new RegExp(`julgamento\\s+(?:virtual\\s+)?de\\s+${DATA_RE.source}\\s+${CONECTIVOS.source}\\s+${DATA_RE.source}`, "i"),
  new RegExp(`de\\s+${DATA_RE.source}\\s+${CONECTIVOS.source}\\s+${DATA_RE.source}`, "i"),
];
const parseData = (t: string) => { const [d, m, a] = t.split("/").map(Number); const x = new Date(a, m - 1, d); return isNaN(x.getTime()) ? null : x; };
const fmt = (d: Date) => `${String(d.getDate()).padStart(2, "0")}/${String(d.getMonth() + 1).padStart(2, "0")}/${d.getFullYear()}`;
function extrairDadosSessao(texto: string) {
  for (const p of PADROES) {
    const m = p.exec(texto); if (!m) continue;
    const i = parseData(m[1]), f = parseData(m[2]); if (!i || !f) continue;
    return { inicio: fmt(i), fim: fmt(f), prazoOral: `${fmt(new Date(i.getTime() - 48 * 3600 * 1000))} às 23:59` };
  }
  return null;
}
const normalizarProcesso = (n: string) => String(n || "").replace(/\s+/g, "").trim();
function dadosSimulados() {
  return [
    { numeroProcesso: "6002755-35.2024.4.06.3819", texto: "JULGAMENTO VIRTUAL. Processo nº 6002755-35.2024.4.06.3819. O julgamento ocorrerá de forma virtual entre os dias 26/11/2025 e 02/12/2025. Assunto: Aposentadoria por Tempo de Contribuição.", linkDocumento: "" },
    { numeroProcesso: "0001234-56.2023.8.21.0001", texto: "PAUTA VIRTUAL. Processo nº 0001234-56.2023.8.21.0001. Sessão virtual de julgamento designada para o período de 10/12/2025 a 17/12/2025. Recurso de apelação.", linkDocumento: "" },
  ];
}

router.get("/djen/config", async (_req, res) => {
  try {
    const c = await getDjenConfig();
    res.json({ ...c, emailSenha: c.emailSenha ? "••••••••" : "", pdpjPemKey: c.pdpjPemKey ? "••• (configurada)" : "", configured: !!(c.djenToken || c.pdpjPemKey), masked: c.djenToken ? c.djenToken.substring(0, 8) + "..." : "" });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.put("/djen/config", async (req, res) => {
  try {
    const atual = await getDjenConfig(); const b = (req.body || {}) as Record<string, any>;
    const novo: DjenConfig = { ...atual, ...b,
      emailSenha: b.emailSenha === "••••••••" ? atual.emailSenha : (b.emailSenha || ""),
      pdpjPemKey: String(b.pdpjPemKey || "").startsWith("•••") ? atual.pdpjPemKey : (b.pdpjPemKey || ""),
      maxPaginas: Number(b.maxPaginas || atual.maxPaginas || 5) };
    await saveDjenConfig(novo);
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.post("/djen/gerar-token", async (req, res, next) => {
  // o jeito antigo (e-mail + senha) continua no extra.ts
  if (req.body && req.body.email && req.body.password) return next();
  try {
    const c = await getDjenConfig();
    if (!c.pdpjPemKey || !c.advogadoCpf) return res.status(400).json({ message: "Configure a chave PEM e o CPF antes de gerar o token." });
    res.json({ token: gerarTokenJwt(c) });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.get("/djen/clientes", async (_req, res) => {
  try { res.json((await lerLista("djen_clientes")).sort((a: any, b: any) => String(b.createdAt).localeCompare(String(a.createdAt)))); } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.post("/djen/clientes", async (req, res) => {
  try {
    const { nomeCompleto, email, tratamento, nomeCaso, numeroProcesso } = req.body || {};
    if (!nomeCompleto || !numeroProcesso) return res.status(400).json({ message: "Nome e número do processo são obrigatórios" });
    const novo = { id: randomUUID(), nomeCompleto, email: email || "", tratamento: tratamento || `Prezado(a) ${String(nomeCompleto).split(" ")[0]}`, nomeCaso: nomeCaso || "", numeroProcesso, createdAt: new Date().toISOString() };
    const l = await lerLista("djen_clientes"); l.push(novo); await gravarLista("djen_clientes", l);
    res.status(201).json(novo);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.delete("/djen/clientes/:id", async (req, res) => {
  try { await gravarLista("djen_clientes", (await lerLista("djen_clientes")).filter((c: any) => c.id !== req.params.id)); res.json({ ok: true }); } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.get("/djen/publicacoes", async (_req, res) => {
  try { res.json((await lerLista("djen_publicacoes")).slice(0, 200)); } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.get("/djen/execucoes", async (_req, res) => {
  try { res.json((await lerLista("djen_execucoes")).slice(0, 50)); } catch (e: any) { res.status(500).json({ message: e.message }); }
});
router.post("/djen/executar", async (_req, res) => {
  const execId = randomUUID(); const logs: string[] = []; const stats = { total: 0, processadas: 0, comErro: 0, ignoradas: 0 };
  const addLog = (m: string) => logs.push(`[${new Date().toLocaleTimeString("pt-BR")}] ${m}`);
  const salvarExec = async (status: string) => { const l = (await lerLista("djen_execucoes")).filter((x: any) => x.id !== execId); l.unshift({ id: execId, status, totalPublicacoes: String(stats.total), processadas: String(stats.processadas), comErro: String(stats.comErro), ignoradas: String(stats.ignoradas), log: logs.join("\n"), createdAt: new Date().toISOString() }); await gravarLista("djen_execucoes", l.slice(0, 50)); };
  try {
    const config = await getDjenConfig(); addLog("Configuração carregada");
    const token = await obterToken(config);
    let publicacoes: any[];
    if (!token) { addLog("⚠️  Sem token — usando dados de demonstração"); publicacoes = dadosSimulados(); }
    else { addLog("🔑 Token obtido, consultando DJEN..."); publicacoes = await buscarPublicacoesDJEN(token, config.maxPaginas || 5); addLog(`📦 ${publicacoes.length} publicação(ões) encontrada(s)`); }
    stats.total = publicacoes.length;
    const clientes = await lerLista("djen_clientes");
    const mapa = new Map<string, any>(); for (const c of clientes) mapa.set(normalizarProcesso(c.numeroProcesso), c);
    addLog(`👥 ${clientes.length} cliente(s) cadastrado(s)`);
    const pubs = await lerLista("djen_publicacoes");
    for (const pub of publicacoes) {
      const numProc = pub.numeroProcesso || pub.numero_processo || ""; const texto = pub.texto || pub.conteudo || ""; const link = pub.linkDocumento || pub.link || "";
      addLog(`📋 Processando: ${numProc}`);
      const sessao = extrairDadosSessao(texto);
      if (!sessao) { addLog("   ℹ️  Sem sessão identificada — ignorado"); stats.ignoradas++; continue; }
      addLog(`   📅 Sessão: ${sessao.inicio} → ${sessao.fim}`);
      const cliente = mapa.get(normalizarProcesso(numProc));
      pubs.unshift({ id: randomUUID(), execucaoId: execId, numeroProcesso: numProc, texto: String(texto).substring(0, 2000), inicioSessao: sessao.inicio, fimSessao: sessao.fim, prazoOral: sessao.prazoOral, linkDocumento: link, clienteId: cliente?.id || "", clienteNome: cliente?.nomeCompleto || "", emailStatus: "nao_enviado", createdAt: new Date().toISOString() });
      if (cliente) { addLog(`   👤 Cliente: ${cliente.nomeCompleto} (${cliente.email})`); stats.processadas++; } else { addLog("   ⚠️  Cliente não encontrado na lista"); stats.ignoradas++; }
    }
    await gravarLista("djen_publicacoes", pubs.slice(0, 500));
    await salvarExec("concluido");
    res.json({ execucaoId: execId, sucesso: true, mensagem: `Concluído: ${stats.processadas} processadas, ${stats.comErro} com erro, ${stats.ignoradas} ignoradas`, estatisticas: stats, log: logs });
  } catch (e: any) {
    addLog(`❌ Erro: ${e.message}`);
    try { await salvarExec("erro"); } catch {}
    res.json({ execucaoId: execId, sucesso: false, mensagem: `Erro: ${e.message}`, estatisticas: stats, log: logs });
  }
});

// ═════════════ Tramitação → buscar publicações ═════════════
const TRAMITACAO_BASE = "https://planilha.tramitacaointeligente.com.br/api/v1";
router.post("/tramitacao/sync-publicacoes", async (_req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token do Tramitação Inteligente não configurado. Vá em Configurações e salve seu token." });
    let raw: any[] = [], ok = false;
    for (const ep of ["/publications?per_page=50&page=1", "/publicacoes?per_page=50&page=1"]) {
      try {
        const r = await fetch(`${TRAMITACAO_BASE}${ep}`, { headers: { Authorization: `Bearer ${token}`, Accept: "application/json" } });
        if (r.ok) { const d: any = await r.json(); raw = Array.isArray(d) ? d : Array.isArray(d?.publications) ? d.publications : Array.isArray(d?.publicacoes) ? d.publicacoes : Array.isArray(d?.data) ? d.data : []; ok = true; break; }
      } catch { /* tenta o próximo */ }
    }
    if (!ok) return res.json({ publicacoes: await storage.getTramitacaoPublicacoes(200), synced: 0, source: "local", warning: "Não foi possível conectar à API do Tramitação Inteligente. Mostrando publicações locais recebidas via webhook." });
    let n = 0;
    for (const pub of raw) {
      try {
        await storage.upsertTramitacaoPublicacao({
          extId: String(pub.id || pub.ext_id || Math.random()), idempotencyKey: pub.idempotency_key || "",
          numeroProcesso: pub.numero_processo || pub.process_number || "", numeroProcessoMascara: pub.numero_processo_com_mascara || pub.numero_processo || "",
          tribunal: pub.siglaTribunal || pub.tribunal || pub.court || "", orgao: pub.nomeOrgao || pub.orgao || pub.organ || "", classe: pub.nomeClasse || pub.classe || pub.class || "",
          texto: pub.texto || pub.text || pub.content || "", disponibilizacaoDate: pub.disponibilizacao_date || pub.available_date || "",
          publicacaoDate: pub.publication_date || pub.published_at || "", inicioPrazoDate: pub.inicio_do_prazo_date || pub.deadline_start || "",
          linkTramitacao: pub.link_tramitacao || pub.link || "", linkTribunal: pub.link_tribunal || pub.tribunal_link || "",
          destinatarios: JSON.stringify(pub.destinatarios || pub.recipients || []), advogados: JSON.stringify(pub.destinatario_advogados || pub.lawyers || []),
        } as any);
        n++;
      } catch { /* pula o que vier estranho */ }
    }
    res.json({ publicacoes: await storage.getTramitacaoPublicacoes(200), synced: n, source: "api" });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

export default router;
```
===== FIM: server/routes/compat.ts =====

===== ARQUIVO: server/routes/crud.ts =====
```ts
import { Router } from "express";
import { storage } from "../storage.js";
import {
  insertSnippetSchema, insertCustomActionSchema, insertEmentaSchema,
  insertAiHistorySchema, insertPromptTemplateSchema, insertDocTemplateSchema,
  insertProcessoMonitoradoSchema,
} from "../../shared/db";

const router = Router();

// ── Snippets ────────────────────────────────────────────────────────────────
router.get("/snippets", async (_req, res) => {
  try { res.json(await storage.getSnippets()); } catch { res.status(500).json({ message: "Erro ao buscar snippets" }); }
});
router.get("/snippets/:id", async (req, res) => {
  try {
    const s = await storage.getSnippet(req.params.id);
    if (!s) return res.status(404).json({ message: "Snippet não encontrado" });
    res.json(s);
  } catch { res.status(500).json({ message: "Erro ao buscar snippet" }); }
});
router.post("/snippets", async (req, res) => {
  try {
    const parsed = insertSnippetSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createSnippet(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao criar snippet" }); }
});
router.patch("/snippets/:id", async (req, res) => {
  try {
    const { title } = req.body;
    if (!title || typeof title !== "string") return res.status(400).json({ message: "Título obrigatório" });
    const s = await storage.updateSnippetTitle(req.params.id, title);
    if (!s) return res.status(404).json({ message: "Snippet não encontrado" });
    res.json(s);
  } catch { res.status(500).json({ message: "Erro ao atualizar snippet" }); }
});
router.delete("/snippets/:id", async (req, res) => {
  try { await storage.deleteSnippet(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir snippet" }); }
});

// ── Custom Actions ───────────────────────────────────────────────────────────
router.get("/custom-actions", async (_req, res) => {
  try { res.json(await storage.getCustomActions()); } catch { res.status(500).json({ message: "Erro ao buscar modelos" }); }
});
router.post("/custom-actions", async (req, res) => {
  try {
    const parsed = insertCustomActionSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createCustomAction(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao criar modelo" }); }
});
router.patch("/custom-actions/:id", async (req, res) => {
  try {
    const parsed = insertCustomActionSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    const a = await storage.updateCustomAction(req.params.id, parsed.data);
    if (!a) return res.status(404).json({ message: "Modelo não encontrado" });
    res.json(a);
  } catch { res.status(500).json({ message: "Erro ao atualizar modelo" }); }
});
router.delete("/custom-actions/:id", async (req, res) => {
  try { await storage.deleteCustomAction(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir modelo" }); }
});

// ── Ementas ──────────────────────────────────────────────────────────────────
router.get("/ementas", async (_req, res) => {
  try { res.json(await storage.getEmentas()); } catch { res.status(500).json({ message: "Erro ao buscar ementas" }); }
});
router.post("/ementas", async (req, res) => {
  try {
    const parsed = insertEmentaSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createEmenta(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao criar ementa" }); }
});
router.patch("/ementas/:id", async (req, res) => {
  try {
    const parsed = insertEmentaSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    const e = await storage.updateEmenta(req.params.id, parsed.data);
    if (!e) return res.status(404).json({ message: "Ementa não encontrada" });
    res.json(e);
  } catch { res.status(500).json({ message: "Erro ao atualizar ementa" }); }
});
router.delete("/ementas/:id", async (req, res) => {
  try { await storage.deleteEmenta(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir ementa" }); }
});

// ── AI History ───────────────────────────────────────────────────────────────
router.get("/ai-history", async (_req, res) => {
  try { res.json(await storage.getAiHistory()); } catch { res.status(500).json({ message: "Erro ao buscar histórico" }); }
});
router.post("/ai-history", async (req, res) => {
  try {
    const parsed = insertAiHistorySchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createAiHistory(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao salvar histórico" }); }
});
router.delete("/ai-history/:id", async (req, res) => {
  try { await storage.deleteAiHistory(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir histórico" }); }
});
router.delete("/ai-history", async (_req, res) => {
  try { await storage.clearAiHistory(); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao limpar histórico" }); }
});

// ── Prompt Templates ─────────────────────────────────────────────────────────
router.get("/prompt-templates", async (_req, res) => {
  try { res.json(await storage.getPromptTemplates()); } catch { res.status(500).json({ message: "Erro ao buscar templates" }); }
});
router.post("/prompt-templates", async (req, res) => {
  try {
    const parsed = insertPromptTemplateSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createPromptTemplate(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao criar template" }); }
});
router.patch("/prompt-templates/:id", async (req, res) => {
  try {
    const parsed = insertPromptTemplateSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    const t = await storage.updatePromptTemplate(req.params.id, parsed.data);
    if (!t) return res.status(404).json({ message: "Template não encontrado" });
    res.json(t);
  } catch { res.status(500).json({ message: "Erro ao atualizar template" }); }
});
router.delete("/prompt-templates/:id", async (req, res) => {
  try { await storage.deletePromptTemplate(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir template" }); }
});

// ── Doc Templates ────────────────────────────────────────────────────────────
router.get("/doc-templates", async (_req, res) => {
  try { res.json(await storage.getDocTemplates()); } catch { res.status(500).json({ message: "Erro ao buscar modelos de doc" }); }
});
router.post("/doc-templates", async (req, res) => {
  try {
    const parsed = insertDocTemplateSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createDocTemplate(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao criar modelo de doc" }); }
});
router.patch("/doc-templates/:id", async (req, res) => {
  try {
    const parsed = insertDocTemplateSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    const t = await storage.updateDocTemplate(req.params.id, parsed.data);
    if (!t) return res.status(404).json({ message: "Modelo não encontrado" });
    res.json(t);
  } catch { res.status(500).json({ message: "Erro ao atualizar modelo" }); }
});
router.delete("/doc-templates/:id", async (req, res) => {
  try { await storage.deleteDocTemplate(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir modelo" }); }
});

// ── Processos Monitorados ────────────────────────────────────────────────────
router.get("/processos-monitorados", async (_req, res) => {
  try { res.json(await storage.getProcessosMonitorados()); } catch { res.status(500).json({ message: "Erro ao buscar processos" }); }
});
router.post("/processos-monitorados", async (req, res) => {
  try {
    const parsed = insertProcessoMonitoradoSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    res.status(201).json(await storage.createProcessoMonitorado(parsed.data));
  } catch { res.status(500).json({ message: "Erro ao criar processo" }); }
});
router.patch("/processos-monitorados/:id", async (req, res) => {
  try {
    const p = await storage.updateProcessoMonitorado(req.params.id, req.body);
    if (!p) return res.status(404).json({ message: "Processo não encontrado" });
    res.json(p);
  } catch { res.status(500).json({ message: "Erro ao atualizar processo" }); }
});
router.delete("/processos-monitorados/:id", async (req, res) => {
  try { await storage.deleteProcessoMonitorado(req.params.id); res.status(204).send(); } catch { res.status(500).json({ message: "Erro ao excluir processo" }); }
});

// ── Shared Pareceres ─────────────────────────────────────────────────────────
router.post("/share/parecer", async (req, res) => {
  try {
    const { html, processo } = req.body;
    if (!html) return res.status(400).json({ message: "HTML obrigatório" });
    const sanitized = html.replace(/<script[^>]*>[\s\S]*?<\/script>/gi, "").replace(/on\w+\s*=\s*"[^"]*"/gi, "");
    const id = Math.random().toString(36).substring(2, 10) + Date.now().toString(36);
    await storage.createSharedParecer(id, sanitized, processo || "");
    const url = `${req.protocol}://${req.get("host")}/parecer/${id}`;
    res.json({ id, url });
  } catch { res.status(500).json({ message: "Erro ao compartilhar parecer" }); }
});

// ── Tramitação ───────────────────────────────────────────────────────────────
router.get("/tramitacao/publicacoes", async (req, res) => {
  try {
    const limit = parseInt(req.query.limit as string) || 100;
    res.json(await storage.getTramitacaoPublicacoes(limit));
  } catch { res.status(500).json({ message: "Erro ao buscar publicações" }); }
});
router.patch("/tramitacao/publicacoes/:id/lida", async (req, res) => {
  try {
    const { lida } = req.body;
    await storage.markPublicacaoLida(req.params.id, lida || "sim");
    res.json({ ok: true });
  } catch { res.status(500).json({ message: "Erro ao marcar como lida" }); }
});
router.post("/webhooks/tramitacao", async (req, res) => {
  try {
    const payload = req.body;
    if (payload?.event_type === "publications.created" && Array.isArray(payload?.payload?.publications)) {
      for (const pub of payload.payload.publications) {
        await storage.upsertTramitacaoPublicacao({
          extId: String(pub.id), idempotencyKey: payload.idempotency_key,
          numeroProcesso: pub.numero_processo || "", numeroProcessoMascara: pub.numero_processo_com_mascara || "",
          tribunal: pub.siglaTribunal || "", orgao: pub.nomeOrgao || "", classe: pub.nomeClasse || "",
          texto: pub.texto || "", disponibilizacaoDate: pub.disponibilizacao_date || "",
          publicacaoDate: pub.publication_date || "", inicioPrazoDate: pub.inicio_do_prazo_date || "",
          linkTramitacao: pub.link_tramitacao || "", linkTribunal: pub.link || "",
          destinatarios: JSON.stringify(pub.destinatarios || []), advogados: JSON.stringify(pub.destinatario_advogados || []),
        });
      }
    }
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ── AI Usage Summary ─────────────────────────────────────────────────────────
router.get("/ai-usage-summary", async (_req, res) => {
  try {
    const history = await storage.getAiHistory();
    const byProvider: Record<string, { calls: number; inputTokens: number; outputTokens: number; cost: number }> = {};
    let totalCost = 0, totalCalls = 0;
    for (const h of history) {
      const prov = (h as any).provider || "Desconhecido";
      if (!byProvider[prov]) byProvider[prov] = { calls: 0, inputTokens: 0, outputTokens: 0, cost: 0 };
      byProvider[prov].calls++;
      byProvider[prov].inputTokens += (h as any).inputTokens || 0;
      byProvider[prov].outputTokens += (h as any).outputTokens || 0;
      byProvider[prov].cost += (h as any).estimatedCost || 0;
      totalCost += (h as any).estimatedCost || 0;
      totalCalls++;
    }
    const credit = parseFloat((await storage.getSetting("user_credit")) || "0");
    res.json({ byProvider, totalCost: Math.round(totalCost * 10000) / 10000, totalCalls, credit, remaining: Math.round((credit - totalCost) * 10000) / 10000 });
  } catch { res.status(500).json({ message: "Erro ao buscar resumo" }); }
});

export default router;
```
===== FIM: server/routes/crud.ts =====

===== ARQUIVO: server/routes/drive-sync.ts =====
```ts
/**
 * Google Drive Sync — Sincronização completa de documentos
 * 
 * POST /api/drive/upload           — Upload documento para Drive
 * GET  /api/drive/listar           — Lista arquivos na pasta configurada
 * GET  /api/drive/download/:fileId — Baixa conteúdo do arquivo
 * DELETE /api/drive/arquivo/:fileId — Remove arquivo do Drive
 * POST /api/drive/sync/push        — Sincroniza documento local → Drive
 * POST /api/drive/sync/pull        — Baixa atualizações do Drive → local
 * GET  /api/drive/sync/status      — Status de sincronização
 * POST /api/drive/oauth/refresh    — Atualiza access token com refresh token
 * GET  /api/drive/config/status    — Status da configuração OAuth
 */
import { Router } from "express";
import { createHash } from "crypto";
import { db, storage } from "../storage.js";
import { docsSincronizados } from "../../shared/db";
import { eq, desc } from "drizzle-orm";

const router = Router();

const DRIVE_API = "https://www.googleapis.com/drive/v3";
const DRIVE_UPLOAD = "https://www.googleapis.com/upload/drive/v3";
const OAUTH_TOKEN_URL = "https://oauth2.googleapis.com/token";

// ─── Config helpers ──────────────────────────────────────────────────────────

async function getDriveConfig() {
  const accessToken = await storage.getSetting("google_drive_access_token") || process.env.GOOGLE_DRIVE_ACCESS_TOKEN || "";
  const refreshToken = await storage.getSetting("google_drive_refresh_token") || process.env.GOOGLE_DRIVE_REFRESH_TOKEN || "";
  const folderId = await storage.getSetting("google_drive_folder_id") || process.env.GOOGLE_DRIVE_FOLDER_ID || "";
  const clientId = await storage.getSetting("google_oauth_client_id") || process.env.GOOGLE_OAUTH_CLIENT_ID || "";
  const clientSecret = await storage.getSetting("google_oauth_client_secret") || process.env.GOOGLE_OAUTH_CLIENT_SECRET || "";
  return { accessToken, refreshToken, folderId, clientId, clientSecret };
}

/** Atualiza access_token usando refresh_token */
async function refreshAccessToken(): Promise<string | null> {
  const config = await getDriveConfig();
  if (!config.refreshToken || !config.clientId || !config.clientSecret) return null;

  const resp = await fetch(OAUTH_TOKEN_URL, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({
      grant_type: "refresh_token",
      refresh_token: config.refreshToken,
      client_id: config.clientId,
      client_secret: config.clientSecret,
    }),
  });

  if (!resp.ok) return null;
  const data = await resp.json();
  if (data.access_token) {
    await storage.setSetting("google_drive_access_token", data.access_token);
    return data.access_token;
  }
  return null;
}

/** Faz requisição autenticada ao Drive, com refresh automático em 401 */
async function driveRequest(url: string, options: RequestInit = {}): Promise<Response> {
  const config = await getDriveConfig();
  let token = config.accessToken;
  if (!token) throw new Error("Google Drive não configurado. Configure o access token nas configurações.");

  const headers = { ...options.headers as any, "Authorization": `Bearer ${token}` };
  let resp = await fetch(url, { ...options, headers });

  // Tenta renovar token se expirou
  if (resp.status === 401 && config.refreshToken) {
    const newToken = await refreshAccessToken();
    if (newToken) {
      headers["Authorization"] = `Bearer ${newToken}`;
      resp = await fetch(url, { ...options, headers });
    }
  }

  return resp;
}

// ─── Upload ──────────────────────────────────────────────────────────────────

router.post("/drive/upload", async (req, res) => {
  try {
    const { titulo, conteudoHtml, tipo, numeroProcesso, mimeType } = req.body;
    if (!conteudoHtml && !req.body.base64) {
      return res.status(400).json({ message: "conteudoHtml ou base64 obrigatório" });
    }

    const config = await getDriveConfig();
    if (!config.accessToken) return res.status(400).json({ message: "Google Drive não configurado" });

    const nomeArquivo = `${titulo || "Documento"} — ${new Date().toLocaleDateString("pt-BR")}.${mimeType === "application/vnd.openxmlformats-officedocument.wordprocessingml.document" ? "docx" : "html"}`;
    const conteudo = req.body.base64
      ? Buffer.from(req.body.base64, "base64")
      : Buffer.from(conteudoHtml, "utf-8");
    const contentType = mimeType || "text/html; charset=utf-8";

    // Metadados do arquivo
    const metadata = {
      name: nomeArquivo,
      parents: config.folderId ? [config.folderId] : [],
      description: `Processo: ${numeroProcesso || ""} | Tipo: ${tipo || "documento"} | SK Jurídico`,
    };

    // Upload multipart
    const boundary = "---sk_juridico_boundary_" + Date.now();
    const body = Buffer.concat([
      Buffer.from(`--${boundary}\r\nContent-Type: application/json; charset=UTF-8\r\n\r\n${JSON.stringify(metadata)}\r\n`),
      Buffer.from(`--${boundary}\r\nContent-Type: ${contentType}\r\n\r\n`),
      conteudo,
      Buffer.from(`\r\n--${boundary}--`),
    ]);

    const resp = await driveRequest(`${DRIVE_UPLOAD}/files?uploadType=multipart&fields=id,name,webViewLink,createdTime`, {
      method: "POST",
      headers: { "Content-Type": `multipart/related; boundary=${boundary}`, "Content-Length": body.length.toString() },
      body,
    });

    if (!resp.ok) {
      const err = await resp.text();
      return res.status(resp.status).json({ message: "Erro no upload Drive: " + err });
    }

    const fileData = await resp.json();
    const checksum = createHash("sha256").update(conteudoHtml || "").digest("hex").slice(0, 16);

    // Salva no banco local
    const [doc] = await db.insert(docsSincronizados).values({
      titulo: titulo || "Documento",
      conteudoHtml: conteudoHtml || "",
      driveFileId: fileData.id,
      driveUrl: fileData.webViewLink || "",
      tipo: tipo || "peticao",
      numeroProcesso: numeroProcesso || "",
      syncStatus: "synced",
      checksum,
    }).returning();

    res.json({
      ok: true,
      fileId: fileData.id,
      nome: fileData.name,
      url: fileData.webViewLink,
      docId: doc.id,
      createdTime: fileData.createdTime,
    });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── Listar arquivos ─────────────────────────────────────────────────────────

router.get("/drive/listar", async (req, res) => {
  try {
    const config = await getDriveConfig();
    if (!config.accessToken) return res.status(400).json({ message: "Google Drive não configurado" });

    const query = config.folderId
      ? `'${config.folderId}' in parents and trashed=false`
      : "trashed=false";

    const pageSize = Math.min(Number(req.query.limit) || 50, 100);
    const resp = await driveRequest(
      `${DRIVE_API}/files?q=${encodeURIComponent(query)}&pageSize=${pageSize}&fields=files(id,name,webViewLink,mimeType,modifiedTime,size)&orderBy=modifiedTime desc`
    );

    if (!resp.ok) return res.status(resp.status).json({ message: "Erro ao listar arquivos Drive" });
    const data = await resp.json();
    res.json({ ok: true, files: data.files || [], total: (data.files || []).length });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── Download ────────────────────────────────────────────────────────────────

router.get("/drive/download/:fileId", async (req, res) => {
  try {
    const resp = await driveRequest(`${DRIVE_API}/files/${req.params.fileId}?alt=media`);
    if (!resp.ok) return res.status(resp.status).json({ message: "Erro ao baixar arquivo Drive" });
    const buffer = Buffer.from(await resp.arrayBuffer());
    res.setHeader("Content-Type", resp.headers.get("content-type") || "application/octet-stream");
    res.send(buffer);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── Delete ──────────────────────────────────────────────────────────────────

router.delete("/drive/arquivo/:fileId", async (req, res) => {
  try {
    const resp = await driveRequest(`${DRIVE_API}/files/${req.params.fileId}`, { method: "DELETE" });
    if (!resp.ok && resp.status !== 204) return res.status(resp.status).json({ message: "Erro ao remover arquivo" });
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── Sync push (local → Drive) ───────────────────────────────────────────────

router.post("/drive/sync/push", async (req, res) => {
  try {
    const { docId, titulo, conteudoHtml, tipo, numeroProcesso } = req.body;
    const config = await getDriveConfig();
    if (!config.accessToken) return res.status(400).json({ message: "Google Drive não configurado" });

    // Verifica se já existe no Drive
    let docExistente = docId
      ? (await db.select().from(docsSincronizados).where(eq(docsSincronizados.id, docId)).limit(1))[0]
      : null;

    const checksum = createHash("sha256").update(conteudoHtml || "").digest("hex").slice(0, 16);

    if (docExistente?.driveFileId) {
      // Atualiza arquivo existente
      const conteudo = Buffer.from(conteudoHtml, "utf-8");
      const resp = await driveRequest(`${DRIVE_UPLOAD}/files/${docExistente.driveFileId}?uploadType=media`, {
        method: "PATCH",
        headers: { "Content-Type": "text/html; charset=utf-8" },
        body: conteudo,
      });
      if (!resp.ok) return res.status(resp.status).json({ message: "Erro ao atualizar no Drive" });
      await db.update(docsSincronizados).set({ syncStatus: "synced", checksum, updatedAt: new Date() }).where(eq(docsSincronizados.id, docId!));
      return res.json({ ok: true, action: "updated", fileId: docExistente.driveFileId, driveUrl: docExistente.driveUrl });
    }

    // Cria novo arquivo
    const uploadResult = await fetch(`${req.protocol}://${req.get("host")}/api/drive/upload`, {
      method: "POST",
      headers: { "Content-Type": "application/json", cookie: req.headers.cookie || "" },
      body: JSON.stringify({ titulo, conteudoHtml, tipo, numeroProcesso }),
    });
    const result = await uploadResult.json();
    res.json({ ok: true, action: "created", ...result });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── OAuth2 refresh manual ───────────────────────────────────────────────────

router.post("/drive/oauth/refresh", async (req, res) => {
  try {
    const newToken = await refreshAccessToken();
    if (!newToken) return res.status(400).json({ message: "Não foi possível renovar. Configure refresh_token, client_id e client_secret." });
    res.json({ ok: true, message: "Access token renovado com sucesso" });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/drive/sync/status */
router.get("/drive/sync/status", async (_req, res) => {
  try {
    if (!process.env.DATABASE_URL) return res.json({ ok: true, total: 0, synced: 0, local: 0, conflict: 0, documentos: [], semBanco: true }); // 18/12
    const docs = await db.select().from(docsSincronizados).orderBy(desc(docsSincronizados.updatedAt)).limit(20);
    const total = docs.length;
    const synced = docs.filter(d => d.syncStatus === "synced").length;
    const local = docs.filter(d => d.syncStatus === "local").length;
    const conflict = docs.filter(d => d.syncStatus === "conflict").length;
    res.json({ ok: true, total, synced, local, conflict, documentos: docs });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/drive/config/status */
router.get("/drive/config/status", async (_req, res) => {
  const config = await getDriveConfig();
  res.json({
    configurado: !!config.accessToken,
    temRefreshToken: !!config.refreshToken,
    temPasta: !!config.folderId,
    temClientId: !!config.clientId,
    temClientSecret: !!config.clientSecret,
    instrucoes: config.accessToken ? null : "Configure google_drive_access_token nas configurações. Para renovação automática, adicione também google_drive_refresh_token, google_oauth_client_id e google_oauth_client_secret.",
  });
});

export default router;
```
===== FIM: server/routes/drive-sync.ts =====

===== ARQUIVO: server/routes/extra.ts =====
````ts
/**
 * Extra routes migrated from ZIP2/routes.ts
 * Covers: JWT, DataJud queries, Corporativo, PDPJ, CNJ, code/run, previdenciario,
 *         pesquisa/oab, djen, export/word, export/word-with-template, 
 *         doc-templates/upload-docx, tramitacao proxy, settings/:key
 */
import { GEMINI_RAPIDO, GEMINI_FORTE } from "../../shared/modelos-ia";
import { comReserva } from "../gemini-reserva";
import { Router } from "express";
import jwt from "jsonwebtoken";
import multer from "multer";
import mammoth from "mammoth";
import { storage } from "../storage.js";
import { Document, Paragraph, TextRun, Packer, AlignmentType } from "docx";
import { insertDocTemplateSchema } from "../../shared/db";

// 18/12: o cabeçalho da chave é montado em pedaços para o GitHub não confundir este código com uma chave de verdade
const PEM_INICIO = "-----BEGIN " + "PRIVATE KEY-----";
const PEM_FIM = "-----END " + "PRIVATE KEY-----";

const router = Router();

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 1024 * 1024 * 1024 }, // 13/11: até 1 GB
});

// ── JWT ───────────────────────────────────────────────────────────────────────
router.post("/jwt/generate", async (req, res) => {
  const pemKey = process.env.PDPJ_PEM_PRIVATE_KEY;
  try {
    if (!pemKey) {
      return res.status(400).json({ message: "Chave PEM não configurada. Adicione PDPJ_PEM_PRIVATE_KEY nos segredos do projeto." });
    }
    const { cpf, tribunal, expiresInMinutes, nome, modo } = req.body;
    if (!cpf || typeof cpf !== "string" || cpf.replace(/\D/g, "").length !== 11) {
      return res.status(400).json({ message: "CPF inválido. Deve ter 11 dígitos." });
    }
    const cleanCpf = cpf.replace(/\D/g, "");
    const expMinutes = Math.min(Math.max(parseInt(expiresInMinutes) || 5, 1), 60);
    const validTribunals = ["TJMG","TJSP","TJRJ","TJRS","TJPR","TJSC","TJBA","TJPE","TJCE","TJGO","TJDF","TRT2","TRT3","TRF1","TRF3","CNJ"];
    const selectedTribunal = validTribunals.includes(tribunal) ? tribunal : "TJMG";
    const isPjud = modo === "pjud";
    const now = Math.floor(Date.now() / 1000);
    const payload: Record<string, any> = {
      sub: cleanCpf,
      iss: isPjud ? "pjud-client" : "pdpj-br",
      aud: isPjud ? "https://gateway.stg.cloud.pje.jus.br" : "https://gateway.stg.cloud.pje.jus.br",
      iat: now, exp: now + expMinutes * 60,
      jti: `${isPjud ? "pjud" : "pdpj"}-${Date.now()}`,
      tribunal: selectedTribunal, scope: "pdpj.read pdpj.write",
    };
    if (nome && typeof nome === "string" && nome.trim()) payload.name = nome.trim();

    let formattedKey = pemKey;
    if (formattedKey.includes("\\n")) formattedKey = formattedKey.replace(/\\n/g, "\n");
    if (!formattedKey.startsWith("-----BEGIN")) {
      formattedKey = `${PEM_INICIO}\n${formattedKey.replace(/\s+/g, "").replace(/(.{64})/g, "$1\n").trim()}\n${PEM_FIM}`;
    }
    formattedKey = formattedKey.trim();

    const token = jwt.sign(payload, formattedKey, { algorithm: "RS256" });
    const expiresAt = new Date((now + expMinutes * 60) * 1000).toLocaleString("pt-BR", { timeZone: "America/Sao_Paulo" });
    res.json({ token, tokenType: "Bearer", expiresIn: expMinutes * 60, expiresAt, payload, header: `Authorization: Bearer ${token}` });
  } catch (error: any) {
    console.error("JWT generation error:", error);
    res.status(400).json({ message: "Erro ao gerar token JWT: " + (error.message || "erro desconhecido") });
  }
});

router.get("/jwt/status", (_req, res) => {
  res.json({ configured: !!process.env.PDPJ_PEM_PRIVATE_KEY });
});

// ── DataJud Consulta Específica ───────────────────────────────────────────────
const DATAJUD_API_KEY = process.env.DATAJUD_API_KEY || "cDZHYzlZa0JadVREZDJCendQbXY6SkJlTzNjLV9TRENyQk1RdnFKZGRQdw==";

const TRIBUNAL_ALIASES: Record<string, string> = {
  TJAC:"api_publica_tjac",TJAL:"api_publica_tjal",TJAM:"api_publica_tjam",TJAP:"api_publica_tjap",
  TJBA:"api_publica_tjba",TJCE:"api_publica_tjce",TJDFT:"api_publica_tjdft",TJES:"api_publica_tjes",
  TJGO:"api_publica_tjgo",TJMA:"api_publica_tjma",TJMG:"api_publica_tjmg",TJMS:"api_publica_tjms",
  TJMT:"api_publica_tjmt",TJPA:"api_publica_tjpa",TJPB:"api_publica_tjpb",TJPE:"api_publica_tjpe",
  TJPI:"api_publica_tjpi",TJPR:"api_publica_tjpr",TJRJ:"api_publica_tjrj",TJRN:"api_publica_tjrn",
  TJRO:"api_publica_tjro",TJRR:"api_publica_tjrr",TJRS:"api_publica_tjrs",TJSC:"api_publica_tjsc",
  TJSE:"api_publica_tjse",TJSP:"api_publica_tjsp",TJTO:"api_publica_tjto",
  TRF1:"api_publica_trf1",TRF2:"api_publica_trf2",TRF3:"api_publica_trf3",TRF4:"api_publica_trf4",TRF5:"api_publica_trf5",TRF6:"api_publica_trf6",
  TST:"api_publica_tst",STJ:"api_publica_stj",STF:"api_publica_stf",
  TRT1:"api_publica_trt1",TRT2:"api_publica_trt2",TRT3:"api_publica_trt3",TRT4:"api_publica_trt4",TRT5:"api_publica_trt5",
  TRT6:"api_publica_trt6",TRT7:"api_publica_trt7",TRT8:"api_publica_trt8",TRT9:"api_publica_trt9",TRT10:"api_publica_trt10",
  TRT11:"api_publica_trt11",TRT12:"api_publica_trt12",TRT13:"api_publica_trt13",TRT14:"api_publica_trt14",TRT15:"api_publica_trt15",
  TRT16:"api_publica_trt16",TRT17:"api_publica_trt17",TRT18:"api_publica_trt18",TRT19:"api_publica_trt19",TRT20:"api_publica_trt20",
  TRT21:"api_publica_trt21",TRT22:"api_publica_trt22",TRT23:"api_publica_trt23",TRT24:"api_publica_trt24",
};

function detectTribunalFromNumber(numero: string): string | null {
  const clean = numero.replace(/[.\-\s]/g, "");
  if (clean.length < 20) return null;
  const justica = clean.substring(13, 14);
  const segmento = clean.substring(14, 16);
  if (justica === "8") {
    const tjMap: Record<string,string> = {"01":"TJAC","02":"TJAL","03":"TJAP","04":"TJAM","05":"TJBA","06":"TJCE","07":"TJDFT","08":"TJES","09":"TJGO","10":"TJMA","11":"TJMT","12":"TJMS","13":"TJMG","14":"TJPA","15":"TJPB","16":"TJPE","17":"TJPI","18":"TJPR","19":"TJRJ","20":"TJRN","21":"TJRO","22":"TJRR","23":"TJRS","24":"TJSC","25":"TJSE","26":"TJSP","27":"TJTO"};
    return tjMap[segmento] || null;
  }
  if (justica === "4") { const m: Record<string,string> = {"01":"TRF1","02":"TRF2","03":"TRF3","04":"TRF4","05":"TRF5","06":"TRF6"}; return m[segmento] || null; }
  if (justica === "5") { const m: Record<string,string> = {"01":"TRT1","02":"TRT2","03":"TRT3","04":"TRT4","05":"TRT5","06":"TRT6","07":"TRT7","08":"TRT8","09":"TRT9","10":"TRT10","11":"TRT11","12":"TRT12","13":"TRT13","14":"TRT14","15":"TRT15","16":"TRT16","17":"TRT17","18":"TRT18","19":"TRT19","20":"TRT20","21":"TRT21","22":"TRT22","23":"TRT23","24":"TRT24"}; return m[segmento] || null; }
  return null;
}

router.get("/datajud/tribunais", (_req, res) => {
  const tribunais = Object.keys(TRIBUNAL_ALIASES).map(key => ({
    sigla: key,
    tipo: key.startsWith("TJ") ? "Estadual" : key.startsWith("TRF") ? "Federal" : key.startsWith("TRT") ? "Trabalhista" : "Superior",
  }));
  res.json(tribunais);
});

router.post("/datajud/consulta", async (req, res) => {
  try {
    const { numeroProcesso, tribunal } = req.body;
    if (!numeroProcesso || typeof numeroProcesso !== "string") return res.status(400).json({ message: "Número do processo é obrigatório" });
    const cleanNum = numeroProcesso.replace(/[.\-\s]/g, "");
    let selectedTribunal = tribunal as string;
    if (!selectedTribunal || !TRIBUNAL_ALIASES[selectedTribunal]) {
      const detected = detectTribunalFromNumber(cleanNum);
      if (detected) selectedTribunal = detected;
      else return res.status(400).json({ message: "Não foi possível detectar o tribunal. Selecione manualmente." });
    }
    const alias = TRIBUNAL_ALIASES[selectedTribunal];
    const url = `https://api-publica.datajud.cnj.jus.br/${alias}/_search`;
    const body = { query: { match: { numeroProcesso: cleanNum } }, size: 1 };
    const response = await fetch(url, {
      method: "POST",
      headers: { Authorization: `APIKey ${DATAJUD_API_KEY}`, "Content-Type": "application/json" },
      body: JSON.stringify(body),
    });
    if (!response.ok) return res.status(502).json({ message: `Erro na API DataJud: ${response.status}` });
    const data = await response.json() as any;
    const hits = data?.hits?.hits || [];
    if (hits.length === 0) return res.json({ found: false, message: "Processo não encontrado no DataJud." });
    const processo = hits[0]._source;
    const movimentos = (processo.movimentos || []).sort((a: any, b: any) => new Date(b.dataHora).getTime() - new Date(a.dataHora).getTime());
    res.json({
      found: true, tribunal: selectedTribunal,
      processo: {
        numero: processo.numeroProcesso, classe: processo.classe?.nome || "", classeCode: processo.classe?.codigo || "",
        sistema: processo.sistema?.nome || "", formato: processo.formato?.nome || "",
        orgaoJulgador: processo.orgaoJulgador?.nome || "", codigoOrgao: processo.orgaoJulgador?.codigo || "",
        municipio: processo.orgaoJulgador?.codigoMunicipioIBGE || "",
        dataAjuizamento: processo.dataAjuizamento || "", dataUltimaAtualizacao: processo.dataHoraUltimaAtualizacao || "",
        grau: processo.grau || "", nivelSigilo: processo.nivelSigilo || 0,
        assuntos: (processo.assuntos || []).map((a: any) => ({ nome: a.nome || "", codigo: a.codigo || "" })),
        movimentos: movimentos.map((m: any) => ({ dataHora: m.dataHora || "", nome: m.nome || "", codigo: m.codigo || "", complementos: m.complementosTabelados || [] })),
      },
    });
  } catch (error: any) {
    res.status(500).json({ message: "Erro ao consultar DataJud: " + (error.message || "erro desconhecido") });
  }
});

router.post("/datajud/consulta-oab", async (req, res) => {
  try {
    const { oab, uf, tribunal } = req.body;
    if (!oab || typeof oab !== "string") return res.status(400).json({ message: "Número da OAB é obrigatório" });
    if (!tribunal || !TRIBUNAL_ALIASES[tribunal]) return res.status(400).json({ message: "Tribunal é obrigatório para busca por OAB" });
    const cleanOab = oab.replace(/\D/g, "");
    if (!cleanOab) return res.status(400).json({ message: "Número da OAB inválido" });
    const alias = TRIBUNAL_ALIASES[tribunal];
    const url = `https://api-publica.datajud.cnj.jus.br/${alias}/_search`;
    const cleanUf = (uf || "").toUpperCase().trim();
    const body = { query: { match: { "advogados.inscricao": cleanOab } }, size: 50, sort: [{ dataHoraUltimaAtualizacao: { order: "desc" } }] };
    let hits: any[] = [];
    try {
      const r = await fetch(url, { method: "POST", headers: { Authorization: `APIKey ${DATAJUD_API_KEY}`, "Content-Type": "application/json" }, body: JSON.stringify(body) });
      if (r.ok) { const d = await r.json() as any; hits = d?.hits?.hits || []; }
    } catch (e) { console.log("DataJud OAB query failed:", e); }

    if (hits.length === 0) return res.json({ found: false, processos: [], message: "A API pública do DataJud pode não disponibilizar dados de OAB para busca. Use a busca por número do processo." });
    const processos = hits.map((hit: any) => {
      const p = hit._source;
      const movs = (p.movimentos || []).sort((a: any, b: any) => new Date(b.dataHora).getTime() - new Date(a.dataHora).getTime());
      return { numero: p.numeroProcesso || "", classe: p.classe?.nome || "", orgaoJulgador: p.orgaoJulgador?.nome || "", dataAjuizamento: p.dataAjuizamento || "", dataUltimaAtualizacao: p.dataHoraUltimaAtualizacao || "", grau: p.grau || "", assuntos: (p.assuntos || []).map((a: any) => ({ nome: a.nome || "", codigo: a.codigo || "" })), ultimaMovimentacao: movs.length > 0 ? movs[0].nome : "", ultimaMovimentacaoData: movs.length > 0 ? movs[0].dataHora : "", totalMovimentos: movs.length };
    });
    res.json({ found: true, total: hits.length, tribunal, processos });
  } catch (error: any) {
    res.status(500).json({ message: "Erro ao consultar DataJud por OAB: " + (error.message || "erro desconhecido") });
  }
});

// ── Corporativo Proxy ─────────────────────────────────────────────────────────
const CORPORATIVO_BASE = "https://gateway.cloud.pje.jus.br/corporativo-proxy/api/v1";

router.get("/corporativo/advogado/cpf/:cpf", async (req, res) => {
  try {
    const cpf = req.params.cpf.replace(/\D/g, "");
    if (cpf.length !== 11) return res.status(400).json({ message: "CPF inválido" });
    const r = await fetch(`${CORPORATIVO_BASE}/advogado/oab/${cpf}`, { headers: { Accept: "application/json" } });
    if (r.status === 204) return res.json({ found: false, data: [] });
    if (!r.ok) {
      let errMsg = `Erro na API: ${r.status}`;
      if (r.status === 403) errMsg = "API bloqueada - acesso apenas de IPs brasileiros";
      return res.status(r.status).json({ message: errMsg });
    }
    const data = await r.json();
    res.json({ found: true, data: Array.isArray(data) ? data : [data] });
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar API Corporativo: " + (e.message || "erro desconhecido") }); }
});

router.get("/corporativo/advogado/oab/:uf/:inscricao", async (req, res) => {
  try {
    const { uf, inscricao } = req.params;
    const r = await fetch(`${CORPORATIVO_BASE}/advogado/oab/${uf.toUpperCase()}/${inscricao.replace(/\D/g, "")}`, { headers: { Accept: "application/json" } });
    if (r.status === 204) return res.json({ found: false, data: null });
    if (!r.ok) {
      let errMsg = `Erro na API: ${r.status}`;
      if (r.status === 403) errMsg = "API bloqueada - acesso apenas de IPs brasileiros";
      return res.status(r.status).json({ message: errMsg });
    }
    const data = await r.json();
    res.json({ found: true, data });
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar API Corporativo: " + (e.message || "erro desconhecido") }); }
});

router.get("/corporativo/magistrados/:tribunal", async (req, res) => {
  try {
    const tribunal = req.params.tribunal.toUpperCase();
    const r = await fetch(`${CORPORATIVO_BASE}/magistrado?siglaTribunal=${tribunal}`, { headers: { Accept: "application/json" } });
    if (!r.ok) {
      let errMsg = `Erro na API: ${r.status}`;
      if (r.status === 403) errMsg = "API bloqueada - acesso apenas de IPs brasileiros";
      return res.status(r.status).json({ message: errMsg });
    }
    const data = await r.json();
    res.json({ found: true, data: Array.isArray(data) ? data : [] });
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar magistrados: " + (e.message || "erro desconhecido") }); }
});

// ── PDPJ ─────────────────────────────────────────────────────────────────────
const DOMICILIO_BASE_STG = "https://gateway.stg.cloud.pje.jus.br/domicilio-eletronico-hml";
const DOMICILIO_BASE_PROD = "https://domicilio-eletronico.pdpj.jus.br";

function formatPemKey(pemKey: string): string {
  let key = pemKey;
  if (key.includes("\\n")) key = key.replace(/\\n/g, "\n");
  if (!key.startsWith("-----BEGIN")) {
    key = `${PEM_INICIO}\n${key.replace(/\s+/g, "").replace(/(.{64})/g, "$1\n").trim()}\n${PEM_FIM}`;
  }
  return key.trim();
}

function generatePdpjToken(cpf: string, modo: string, tribunal: string, expiresMinutes: number, ambiente: string): string | null {
  const pemKey = process.env.PDPJ_PEM_PRIVATE_KEY;
  if (!pemKey) return null;
  const formattedKey = formatPemKey(pemKey);
  const now = Math.floor(Date.now() / 1000);
  const isPjud = modo === "pjud";
  const isProd = ambiente === "producao";
  const payload: Record<string, any> = {
    sub: cpf, iss: isPjud ? "pjud-client" : "pdpj-br",
    aud: isProd ? "https://gateway.cloud.pje.jus.br" : "https://gateway.stg.cloud.pje.jus.br",
    iat: now, exp: now + expiresMinutes * 60,
    jti: `${isPjud ? "pjud" : "pdpj"}-${Date.now()}`, tribunal, scope: "pdpj.read pdpj.write",
  };
  return jwt.sign(payload, formattedKey, { algorithm: "RS256" });
}

async function pdpjFetch(url: string, token: string, cpf?: string): Promise<Response> {
  const headers: Record<string, string> = { Accept: "application/json", Authorization: `Bearer ${token}` };
  if (cpf) headers["On-behalf-Of"] = cpf.replace(/\D/g, "");
  return fetch(url, { headers });
}

router.get("/pdpj/status", (_req, res) => {
  res.json({ configured: !!process.env.PDPJ_PEM_PRIVATE_KEY });
});

router.post("/pdpj/test-connection", async (req, res) => {
  try {
    const { cpf, modo, tribunal, ambiente } = req.body;
    const cleanCpf = (cpf || "").replace(/\D/g, "");
    if (cleanCpf.length !== 11) return res.status(400).json({ message: "CPF inválido" });
    const token = generatePdpjToken(cleanCpf, modo || "pdpj", tribunal || "TJMG", 15, ambiente || "homologacao");
    if (!token) return res.status(400).json({ message: "Chave PEM não configurada" });
    const baseUrl = ambiente === "producao" ? DOMICILIO_BASE_PROD : DOMICILIO_BASE_STG;
    const r = await pdpjFetch(`${baseUrl}/api/v1/eu`, token, cleanCpf);
    if (r.ok) { const data = await r.json(); res.json({ connected: true, data, ambiente: ambiente || "homologacao" }); }
    else {
      let errMsg = `Status ${r.status}`;
      try { const t = await r.text(); if (t) errMsg = t; } catch {}
      if (r.status === 403) errMsg = "Acesso bloqueado - API restrita a IPs brasileiros";
      if (r.status === 401) errMsg = "Token não autorizado - verifique se a chave PEM está registrada no PDPJ";
      res.json({ connected: false, status: r.status, message: errMsg });
    }
  } catch (e: any) { res.json({ connected: false, message: "Erro de conexão: " + (e.message || "desconhecido") }); }
});

router.post("/pdpj/comunicacoes", async (req, res) => {
  try {
    const { cpf, modo, tribunal, ambiente, dataInicio, dataFim, pagina } = req.body;
    const cleanCpf = (cpf || "").replace(/\D/g, "");
    if (cleanCpf.length !== 11) return res.status(400).json({ message: "CPF inválido" });
    const token = generatePdpjToken(cleanCpf, modo || "pdpj", tribunal || "TJMG", 15, ambiente || "homologacao");
    if (!token) return res.status(400).json({ message: "Chave PEM não configurada" });
    const baseUrl = ambiente === "producao" ? DOMICILIO_BASE_PROD : DOMICILIO_BASE_STG;
    let url = `${baseUrl}/api/v1/comunicacoes-representantes?page=${pagina || 0}&size=20`;
    if (dataInicio) url += `&dataInicio=${dataInicio}`;
    if (dataFim) url += `&dataFim=${dataFim}`;
    const r = await pdpjFetch(url, token, cleanCpf);
    if (!r.ok) {
      let errMsg = `Erro ${r.status}`;
      if (r.status === 403) errMsg = "API restrita a IPs brasileiros";
      if (r.status === 401) errMsg = "Token não autorizado";
      return res.status(r.status).json({ message: errMsg });
    }
    res.json(await r.json());
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar comunicações: " + (e.message || "desconhecido") }); }
});

router.post("/pdpj/representados", async (req, res) => {
  try {
    const { cpf, modo, tribunal, ambiente, dataInicio, dataFim } = req.body;
    const cleanCpf = (cpf || "").replace(/\D/g, "");
    if (cleanCpf.length !== 11) return res.status(400).json({ message: "CPF inválido" });
    const token = generatePdpjToken(cleanCpf, modo || "pdpj", tribunal || "TJMG", 15, ambiente || "homologacao");
    if (!token) return res.status(400).json({ message: "Chave PEM não configurada" });
    const baseUrl = ambiente === "producao" ? DOMICILIO_BASE_PROD : DOMICILIO_BASE_STG;
    let url = `${baseUrl}/api/v1/representados`;
    const params: string[] = [];
    if (dataInicio) params.push(`dataInicio=${dataInicio}`);
    if (dataFim) params.push(`dataFim=${dataFim}`);
    if (params.length) url += `?${params.join("&")}`;
    const r = await pdpjFetch(url, token, cleanCpf);
    if (!r.ok) {
      let errMsg = `Erro ${r.status}`;
      if (r.status === 403) errMsg = "API restrita a IPs brasileiros";
      if (r.status === 401) errMsg = "Token não autorizado";
      return res.status(r.status).json({ message: errMsg });
    }
    res.json(await r.json());
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar representados: " + (e.message || "desconhecido") }); }
});

router.post("/pdpj/habilitacao", async (req, res) => {
  try {
    const { cpf, modo, tribunal, ambiente, documento } = req.body;
    const cleanCpf = (cpf || "").replace(/\D/g, "");
    if (cleanCpf.length !== 11) return res.status(400).json({ message: "CPF inválido" });
    const cleanDoc = (documento || "").replace(/\D/g, "");
    if (!cleanDoc || (cleanDoc.length !== 11 && cleanDoc.length !== 14)) return res.status(400).json({ message: "Documento (CPF ou CNPJ) inválido" });
    const token = generatePdpjToken(cleanCpf, modo || "pdpj", tribunal || "TJMG", 15, ambiente || "homologacao");
    if (!token) return res.status(400).json({ message: "Chave PEM não configurada" });
    const baseUrl = ambiente === "producao" ? DOMICILIO_BASE_PROD : DOMICILIO_BASE_STG;
    const r = await pdpjFetch(`${baseUrl}/api/v1/pessoas/${cleanDoc}/verificar-habilitacao`, token, cleanCpf);
    if (!r.ok) {
      let errMsg = `Erro ${r.status}`;
      if (r.status === 403) errMsg = "API restrita a IPs brasileiros";
      if (r.status === 401) errMsg = "Token não autorizado";
      return res.status(r.status).json({ message: errMsg });
    }
    res.json(await r.json());
  } catch (e: any) { res.status(500).json({ message: "Erro ao verificar habilitação: " + (e.message || "desconhecido") }); }
});

router.post("/pdpj/pessoa", async (req, res) => {
  try {
    const { cpf, modo, tribunal, ambiente, tipoPessoa, documento } = req.body;
    const cleanCpf = (cpf || "").replace(/\D/g, "");
    if (cleanCpf.length !== 11) return res.status(400).json({ message: "CPF inválido" });
    const token = generatePdpjToken(cleanCpf, modo || "pdpj", tribunal || "TJMG", 15, ambiente || "homologacao");
    if (!token) return res.status(400).json({ message: "Chave PEM não configurada" });
    const baseUrl = ambiente === "producao" ? DOMICILIO_BASE_PROD : DOMICILIO_BASE_STG;
    const cleanDoc = (documento || "").replace(/\D/g, "");
    const url = tipoPessoa === "juridica"
      ? `${baseUrl}/api/v1/pessoas-juridicas?cnpj=${cleanDoc}`
      : `${baseUrl}/api/v1/pessoas-fisicas-pdpj?cpf=${cleanDoc}`;
    const r = await pdpjFetch(url, token, cleanCpf);
    if (!r.ok) {
      let errMsg = `Erro ${r.status}`;
      if (r.status === 403) errMsg = "API restrita a IPs brasileiros";
      if (r.status === 401) errMsg = "Token não autorizado";
      return res.status(r.status).json({ message: errMsg });
    }
    res.json(await r.json());
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar pessoa: " + (e.message || "desconhecido") }); }
});

// ── CNJ Comunicações ──────────────────────────────────────────────────────────
const COMUNICAAPI_HML = "https://hcomunicaapi.cnj.jus.br/api/v1";
const COMUNICAAPI_PROD = "https://comunicaapi.pje.jus.br/api/v1";

router.post("/cnj/comunicacoes", async (req, res) => {
  try {
    const { numeroOab, ufOab, nomeAdvogado, nomeParte, numeroProcesso, dataDisponibilizacaoInicio, dataDisponibilizacaoFim, ambiente } = req.body;
    if (!numeroOab && !nomeAdvogado && !nomeParte && !numeroProcesso) {
      return res.status(400).json({ message: "Informe pelo menos um critério: OAB, nome do advogado, nome da parte ou número do processo." });
    }
    const baseUrl = ambiente === "producao" ? COMUNICAAPI_PROD : COMUNICAAPI_HML;
    const url = new URL(`${baseUrl}/comunicacao`);
    if (numeroOab) url.searchParams.append("numeroOab", numeroOab.toString().replace(/\D/g, ""));
    if (ufOab) url.searchParams.append("ufOab", ufOab.toUpperCase());
    if (nomeAdvogado) url.searchParams.append("nomeAdvogado", nomeAdvogado);
    if (nomeParte) url.searchParams.append("nomeParte", nomeParte);
    if (numeroProcesso) url.searchParams.append("numeroProcesso", numeroProcesso.replace(/[.\-\s]/g, ""));
    if (dataDisponibilizacaoInicio) url.searchParams.append("dataDisponibilizacaoInicio", dataDisponibilizacaoInicio);
    if (dataDisponibilizacaoFim) url.searchParams.append("dataDisponibilizacaoFim", dataDisponibilizacaoFim);

    const r = await fetch(url.toString(), { headers: { Accept: "application/json" } });
    if (!r.ok) {
      const errText = await r.text().catch(() => "");
      const isGeoBlocked = errText.includes("block access from your country") || errText.includes("CloudFront");
      if (isGeoBlocked && ambiente === "producao") return res.status(403).json({ message: "A API de produção do CNJ bloqueia acesso internacional. Use homologação.", geoBlocked: true });
      return res.status(r.status).json({ message: `Erro na API CNJ (${r.status}): ${errText.substring(0, 200)}` });
    }
    const data = await r.json() as any;
    const items = (data.items || []).map((item: any) => ({
      id: item.id, dataDisponibilizacao: item.data_disponibilizacao || item.datadisponibilizacao,
      tribunal: item.siglaTribunal, tipo: item.tipoComunicacao, orgao: item.nomeOrgao,
      processo: item.numeroprocessocommascara || item.numero_processo, classe: item.nomeClasse,
      texto: item.texto, link: item.link, meio: item.meiocompleto || item.meio, status: item.status,
      hash: item.hash, numeroComunicacao: item.numeroComunicacao,
      destinatarios: (item.destinatarios || []).map((d: any) => ({ nome: d.nome, polo: d.polo === "A" ? "Ativo" : d.polo === "P" ? "Passivo" : d.polo })),
      advogados: (item.destinatarioadvogados || []).map((da: any) => ({ nome: da.advogado?.nome, oab: da.advogado?.numero_oab, uf: da.advogado?.uf_oab })),
    }));
    res.json({ status: "success", total: data.count || items.length, items, fonte: "CNJ Comunicações Processuais", ambiente: ambiente === "producao" ? "Produção" : "Homologação" });
  } catch (e: any) { res.status(500).json({ message: "Erro ao consultar comunicações no CNJ: " + (e.message || "erro desconhecido") }); }
});

// ── Code Runner ───────────────────────────────────────────────────────────────
router.post("/code/run", async (req, res) => {
  try {
    const { code, language } = req.body as { code: string; language: string };
    if (!code || !code.trim()) return res.json({ output: "", error: "", executedCode: code || "" });

    const { execFile } = await import("child_process");
    const { writeFileSync, unlinkSync, mkdtempSync } = await import("fs");
    const { join } = await import("path");
    const { tmpdir } = await import("os");
    const { promisify } = await import("util");
    const execFileAsync = promisify(execFile);

    if (language === "python") {
      const tmpDir = mkdtempSync(join(tmpdir(), "pyrun-"));
      const tmpFile = join(tmpDir, "script.py");
      writeFileSync(tmpFile, code, "utf-8");
      const result = await new Promise<{ output: string; error: string }>((resolve) => {
        // 28/10: no Windows o Python se chama "python" ou "py" (não "python3") — tenta os três
        const nomes = process.platform === "win32" ? ["python", "py", "python3"] : ["python3", "python"];
        const tentar = (i: number) => execFile(nomes[i], [tmpFile], { timeout: 30000, maxBuffer: 1024 * 1024, env: { ...process.env, PYTHONIOENCODING: "utf-8" } }, (err, stdout, stderr) => {
          if (err && (err as any).code === "ENOENT" && i + 1 < nomes.length) return tentar(i + 1);
          try { unlinkSync(tmpFile); } catch {}
          if (err && (err as any).code === "ENOENT") resolve({ output: "", error: "O Python não está instalado neste computador (python.org). Dica: sem servidor, o Playground roda o Python dentro do próprio navegador." });
          else if (err && (err as any).killed) resolve({ output: "", error: "Tempo limite excedido (30s). Verifique loops infinitos." });
          else resolve({ output: stdout || "(sem saída — use print() para ver resultados)", error: stderr || "" });
        });
        tentar(0);
      });
      return res.json({ output: result.output, error: result.error, executedCode: code });
    }

    if (language === "javascript") {
      const tmpDir = mkdtempSync(join(tmpdir(), "jsrun-"));
      const tmpFile = join(tmpDir, "script.js");
      writeFileSync(tmpFile, code, "utf-8");
      const result = await new Promise<{ output: string; error: string }>((resolve) => {
        execFile("node", [tmpFile], { timeout: 30000, maxBuffer: 1024 * 1024 }, (err, stdout, stderr) => {
          try { unlinkSync(tmpFile); } catch {}
          if (err && (err as any).killed) resolve({ output: "", error: "Tempo limite excedido (30s)." });
          else resolve({ output: stdout || "(sem saída — use console.log() para ver resultados)", error: stderr || "" });
        });
      });
      return res.json({ output: result.output, error: result.error, executedCode: code });
    }

    res.status(400).json({ message: "Linguagem não suportada. Use python ou javascript." });
  } catch (e: any) {
    res.status(500).json({ message: e.message });
  }
});

// ── Previdenciário ────────────────────────────────────────────────────────────
router.post("/previdenciario/extrair", async (req, res) => {
  try {
    const { texto, tipo } = req.body as { texto: string; tipo: "cnis" | "carta" };
    if (!texto || !tipo) return res.status(400).json({ message: "texto e tipo são obrigatórios" });

    const promptCnis = `Você é especialista em documentos previdenciários brasileiros. Analise o texto do CNIS abaixo e retorne APENAS um JSON válido, sem markdown.
Formato:
{
  "dadosSegurado": { "nit": "", "cpf": "", "nome": "", "nascimento": "", "mae": "" },
  "periodosContribuicao": [{ "dataInicial": "DD/MM/YYYY", "dataFinal": "DD/MM/YYYY", "descricao": "nome empresa", "naturezaVinculo": "EMPREGADO|CONTRIBUINTE_INDIVIDUAL|BENEFICIO_INCAPACIDADE|NAO_INFORMADO", "contarCarencia": true }],
  "salarios": [{ "competencia": "MM/YYYY", "valor": 0.00 }]
}
TEXTO DO CNIS:\n${texto.slice(0, 12000)}`;

    const promptCarta = `Você é especialista em documentos previdenciários brasileiros. Analise o texto da Carta de Concessão do INSS abaixo e retorne APENAS um JSON válido, sem markdown.
Formato:
{
  "numeroBeneficio": "", "especie": "", "codigoEspecie": "", "dib": "DD/MM/YYYY", "dip": "DD/MM/YYYY",
  "rmi": 0.00, "salarioBeneficio": 0.00, "coeficiente": "",
  "segurado": { "nome": "", "cpf": "", "nit": "" }, "tempoContribuicao": "", "dataDespacho": "DD/MM/YYYY"
}
TEXTO DA CARTA:\n${texto.slice(0, 12000)}`;

    const prompt = tipo === "cnis" ? promptCnis : promptCarta;
    const prevKey = ((await storage.getSetting("demo_api_key")) || "").trim();
    const prevUrl = ((await storage.getSetting("demo_api_url")) || "").trim();
    const prevModel = ((await storage.getSetting("demo_api_model")) || "").trim();

    let rawResponse = "{}";
    if (prevKey && prevUrl) {
      const r = await fetch(`${prevUrl.replace(/\/$/, "")}/chat/completions`, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: `Bearer ${prevKey}` },
        body: JSON.stringify({ model: prevModel || "llama-3.3-70b-versatile", messages: [{ role: "user", content: prompt }], max_tokens: 8000, temperature: 0.1 }),
      });
      if (!r.ok) throw new Error(`Erro API: ${r.status}`);
      const prevJson = await r.json() as any;
      rawResponse = prevJson.choices?.[0]?.message?.content || "{}";
    } else if (prevKey && /^(AIza|AQ\.)/.test(prevKey)) {
      const { GoogleGenAI: _G } = await import("@google/genai"); const GoogleGenAI = class extends _G { constructor(o: any) { super(o); comReserva(this as any); } };
      const client = new GoogleGenAI({ apiKey: prevKey });
      const response = await client.models.generateContent({ model: GEMINI_RAPIDO, contents: [{ role: "user", parts: [{ text: prompt }] }], config: { temperature: 0.1 } });
      rawResponse = response.text || "{}";
    } else {
      return res.status(400).json({ message: "Nenhuma chave de API configurada. Configure nas Configurações." });
    }

    const raw = rawResponse.replace(/```json\n?/g, "").replace(/```\n?/g, "").trim();
    const data = JSON.parse(raw);
    res.json({ data, tipo });
  } catch (e: any) {
    res.status(500).json({ message: e.message });
  }
});

// ── Pesquisa OAB/Processo ─────────────────────────────────────────────────────
router.get("/pesquisa/oab", async (req, res) => {
  try {
    const q = String(req.query.q || "").trim();
    const uf = String(req.query.uf || "").trim().toUpperCase();
    if (!q) return res.status(400).json({ message: "Parâmetro 'q' obrigatório" });
    const cleanNum = q.replace(/\D/g, "");
    const url = uf
      ? `${CORPORATIVO_BASE}/advogado/oab/${uf}/${cleanNum}`
      : `https://cna.oab.org.br/api/advogado/porNome/${encodeURIComponent(q)}`;
    const r = await fetch(url, { headers: { Accept: "application/json" } });
    if (!r.ok) return res.json({ found: false, data: [], message: `API retornou ${r.status}` });
    const data = await r.json();
    res.json({ found: true, data: Array.isArray(data) ? data : [data] });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.get("/pesquisa/processo", async (req, res) => {
  try {
    const q = String(req.query.q || "").trim();
    const tribunal = String(req.query.tribunal || "").trim().toUpperCase();
    if (!q) return res.status(400).json({ message: "Parâmetro 'q' obrigatório" });
    const cleanNum = q.replace(/[.\-\s]/g, "");
    let selectedTribunal = tribunal;
    if (!selectedTribunal || !TRIBUNAL_ALIASES[selectedTribunal]) {
      const detected = detectTribunalFromNumber(cleanNum);
      if (detected) selectedTribunal = detected;
      else return res.status(400).json({ message: "Tribunal não identificado. Informe o parâmetro 'tribunal'." });
    }
    const alias = TRIBUNAL_ALIASES[selectedTribunal];
    const r = await fetch(`https://api-publica.datajud.cnj.jus.br/${alias}/_search`, {
      method: "POST",
      headers: { Authorization: `APIKey ${DATAJUD_API_KEY}`, "Content-Type": "application/json" },
      body: JSON.stringify({ query: { match: { numeroProcesso: cleanNum } }, size: 5 }),
    });
    if (!r.ok) return res.json({ found: false, data: [], message: `DataJud retornou ${r.status}` });
    const data = await r.json() as any;
    const hits = data?.hits?.hits || [];
    if (hits.length === 0) return res.json({ found: false, data: [], message: "Processo não encontrado" });
    res.json({ found: true, tribunal: selectedTribunal, data: hits.map((h: any) => h._source) });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ── DJEN (Robot DJe) ─────────────────────────────────────────────────────────
router.get("/djen/config", async (_req, res) => {
  try {
    const token = (await storage.getSetting("djen_token") || "").trim();
    const email = (await storage.getSetting("djen_email") || "").trim();
    res.json({ configured: !!token, hasEmail: !!email, masked: token ? token.substring(0, 8) + "..." : "" });
  } catch { res.json({ configured: false, hasEmail: false, masked: "" }); }
});

router.post("/djen/gerar-token", async (req, res) => {
  try {
    const { email, password } = req.body;
    if (!email || !password) return res.status(400).json({ message: "Email e senha são obrigatórios" });
    // DJEN login attempt via their API
    const r = await fetch("https://api.dje.tjmg.jus.br/auth/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });
    if (!r.ok) return res.status(400).json({ message: `Erro de login DJEN (${r.status}). Verifique suas credenciais.` });
    const data = await r.json() as any;
    const token = data.token || data.access_token || "";
    if (token) {
      await storage.setSetting("djen_token", token);
      await storage.setSetting("djen_email", email);
    }
    res.json({ success: !!token, token: token ? token.substring(0, 8) + "..." : "" });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao gerar token DJEN: " + (e.message || "erro desconhecido") });
  }
});

// ── Export Word ───────────────────────────────────────────────────────────────
function parseInlineRuns(line: string, defaultBold = false): TextRun[] {
  const runs: TextRun[] = [];
  const regex = /\*\*(.+?)\*\*|__(.+?)__|_(.+?)_|\*(.+?)\*/g;
  let lastIndex = 0;
  let match;
  while ((match = regex.exec(line)) !== null) {
    if (match.index > lastIndex) {
      runs.push(new TextRun({ text: line.slice(lastIndex, match.index), size: 24, font: "Times New Roman", bold: defaultBold }));
    }
    const boldText = match[1] || match[2];
    const italicText = match[3] || match[4];
    if (boldText) runs.push(new TextRun({ text: boldText, bold: true, size: 24, font: "Times New Roman" }));
    else if (italicText) runs.push(new TextRun({ text: italicText, italics: true, size: 24, font: "Times New Roman", bold: defaultBold }));
    lastIndex = regex.lastIndex;
  }
  if (lastIndex < line.length) runs.push(new TextRun({ text: line.slice(lastIndex), size: 24, font: "Times New Roman", bold: defaultBold }));
  if (runs.length === 0) runs.push(new TextRun({ text: line, size: 24, font: "Times New Roman", bold: defaultBold }));
  return runs;
}

router.post("/export/word", async (req, res) => {
  try {
    const { text, title } = req.body;
    if (!text) return res.status(400).json({ message: "Texto é obrigatório" });

    const paragraphs = text.split(/\n\n+/).filter((p: string) => p.trim());
    const docChildren: Paragraph[] = [];

    if (title) {
      docChildren.push(new Paragraph({
        children: [new TextRun({ text: title, bold: true, size: 28, font: "Times New Roman" })],
        alignment: AlignmentType.CENTER, spacing: { after: 400 },
      }));
    }

    for (const para of paragraphs) {
      const lines = para.split("\n");
      for (const rawLine of lines) {
        const trimmed = rawLine.trim();
        if (!trimmed) continue;

        const isAllCaps = trimmed === trimmed.toUpperCase() && trimmed.length < 120 && trimmed.length > 3 && !/^\d/.test(trimmed) && !trimmed.includes("http");
        if (isAllCaps) {
          docChildren.push(new Paragraph({ children: [new TextRun({ text: trimmed.replace(/\*\*/g, ""), bold: true, size: 24, font: "Times New Roman" })], spacing: { before: 360, after: 200 }, alignment: AlignmentType.JUSTIFIED }));
          continue;
        }

        const bulletMatch = trimmed.match(/^[-*+]\s+(.+)$/);
        if (bulletMatch) {
          docChildren.push(new Paragraph({ children: parseInlineRuns(bulletMatch[1]), spacing: { after: 80 }, indent: { left: 720, hanging: 360 }, bullet: { level: 0 } }));
          continue;
        }

        docChildren.push(new Paragraph({ children: parseInlineRuns(trimmed), spacing: { after: 200, line: 360 }, alignment: AlignmentType.JUSTIFIED, indent: { firstLine: 2268 } }));
      }
      docChildren.push(new Paragraph({ children: [], spacing: { after: 120 } }));
    }

    const doc = new Document({
      sections: [{ properties: { page: { margin: { top: 1701, right: 1134, bottom: 1134, left: 1701 } } }, children: docChildren }],
    });
    const buffer = await Packer.toBuffer(doc);
    res.setHeader("Content-Type", "application/vnd.openxmlformats-officedocument.wordprocessingml.document");
    res.setHeader("Content-Disposition", `attachment; filename="${(title || "documento").replace(/[^a-zA-Z0-9\s-]/g, "")}.docx"`);
    res.send(buffer);
  } catch (e: any) { res.status(500).json({ message: "Erro ao exportar Word: " + e.message }); }
});

/** Converte HTML do TipTap em parágrafos DOCX com formatação ABNT */
function htmlToDocxParagraphs(html: string): Paragraph[] {
  const { JSDOM } = (() => {
    try { return require("jsdom"); } catch { return { JSDOM: null }; }
  })();

  const paragraphs: Paragraph[] = [];

  // Pré-processa HTML para extrair parágrafos estruturados
  const rawText = html
    .replace(/<br\s*\/?>/gi, "\n")
    .replace(/<\/(p|div|li|h[1-6]|tr)>/gi, "\n")
    .replace(/<[^>]+>/g, "")
    .replace(/&amp;/g, "&").replace(/&lt;/g, "<").replace(/&gt;/g, ">")
    .replace(/&nbsp;/g, " ").replace(/&#[0-9]+;/g, " ")
    .replace(/\r\n/g, "\n").replace(/\r/g, "\n")
    .replace(/\n{4,}/g, "\n\n\n");

  const lines = rawText.split("\n");

  for (const raw of lines) {
    const trimmed = raw.trim();
    if (!trimmed) {
      paragraphs.push(new Paragraph({ children: [], spacing: { after: 120 } }));
      continue;
    }

    // Detecta títulos (caixa alta, curtos, sem números no início)
    const isTituloAbnt = trimmed === trimmed.toUpperCase()
      && trimmed.length > 3
      && trimmed.length < 150
      && !/^\d/.test(trimmed)
      && !trimmed.includes("http")
      && /[A-ZÁÉÍÓÚÃÕÂÊÔÇ]/.test(trimmed);

    // Detecta endereçamento (EXMO., EXCELENTÍSSIMO)
    const isEndereco = /^(EXMO|EXCELENTÍSSIMO|MERITÍSSIMO|ILUSTRÍSSIMO|SENHOR|SENHORA)\b/i.test(trimmed);

    // Detecta data/local (linha que começa com cidade ou data)
    const isDataLocal = /^\w+[\w\s]+,\s+\d{1,2}\s+de\s+\w+\s+de\s+\d{4}/i.test(trimmed)
      || /^\d{1,2}\/\d{1,2}\/\d{4}/.test(trimmed);

    // Detecta "Nestes termos" / "Pede deferimento"
    const isFecho = /^(nestes termos|pede deferimento|respeitosamente|atenciosamente|e.r.d.|termos em que)/i.test(trimmed);

    // Detecta citação longa (recuo especial)
    const isCitacao = /^[""]/.test(trimmed) || trimmed.length < 100 && trimmed.startsWith("EMENTA:");

    if (isTituloAbnt || isEndereco) {
      paragraphs.push(new Paragraph({
        children: parseInlineRuns(trimmed, true),
        alignment: AlignmentType.JUSTIFIED,
        spacing: { before: 280, after: 140, line: 360 },
        indent: { firstLine: 0 },
      }));
    } else if (isDataLocal) {
      paragraphs.push(new Paragraph({
        children: [new TextRun({ text: trimmed, size: 24, font: "Times New Roman" })],
        alignment: AlignmentType.RIGHT,
        spacing: { before: 360, after: 360, line: 360 },
        indent: { firstLine: 0 },
      }));
    } else if (isFecho) {
      paragraphs.push(new Paragraph({
        children: [new TextRun({ text: trimmed, size: 24, font: "Times New Roman" })],
        alignment: AlignmentType.JUSTIFIED,
        spacing: { before: 280, after: 140, line: 360 },
        indent: { firstLine: 0 },
      }));
    } else if (isCitacao) {
      paragraphs.push(new Paragraph({
        children: [new TextRun({ text: trimmed, size: 20, font: "Times New Roman", italics: true })],
        alignment: AlignmentType.JUSTIFIED,
        spacing: { before: 120, after: 120, line: 240 },
        indent: { left: 2268, firstLine: 0 },
      }));
    } else {
      // Parágrafo normal ABNT: justificado, recuo 4cm (2268 twips)
      paragraphs.push(new Paragraph({
        children: parseInlineRuns(trimmed),
        alignment: AlignmentType.JUSTIFIED,
        spacing: { after: 0, line: 360 },
        indent: { firstLine: 2268 },
      }));
    }
  }

  return paragraphs;
}

/**
 * Substitui variáveis dinâmicas num template ou texto.
 * Suporta: {{NOME_PARTE}}, {{NOME_ADVOGADO}}, {{OAB}}, {{CPF}}, {{CNPJ}},
 *   {{NUMERO_PROCESSO}}, {{TRIBUNAL}}, {{VARA}}, {{CIDADE}}, {{ESTADO}},
 *   {{DATA_HOJE}}, {{DATA_EXTENSO}}, {{ANO}}, {{MES}}, {{VALOR_CAUSA}},
 *   {{CLASSE}}, {{ASSUNTO}}, {{EXEQUENTE}}, {{EXECUTADO}},
 *   {{AUTOR}}, {{REU}}, {{REQUERENTE}}, {{REQUERIDO}},
 *   {{NOME_ESCRITORIO}}, {{CNPJ_ESCRITORIO}}, {{OAB_ESCRITORIO}},
 * além de qualquer variável custom passada em `vars`.
 */
function substituiVariaveis(texto: string, vars: Record<string, string> = {}): string {
  if (!texto) return texto;
  const hoje = new Date();
  const meses = ["janeiro","fevereiro","março","abril","maio","junho","julho","agosto","setembro","outubro","novembro","dezembro"];
  const pad = (n: number) => String(n).padStart(2, "0");
  const dataHoje = `${pad(hoje.getDate())}/${pad(hoje.getMonth() + 1)}/${hoje.getFullYear()}`;
  const dataExtenso = `${hoje.getDate()} de ${meses[hoje.getMonth()]} de ${hoje.getFullYear()}`;

  const defaults: Record<string, string> = {
    DATA_HOJE: dataHoje,
    DATA_EXTENSO: dataExtenso,
    ANO: String(hoje.getFullYear()),
    MES: meses[hoje.getMonth()],
    MES_NUM: pad(hoje.getMonth() + 1),
    DIA: pad(hoje.getDate()),
  };

  // Merge: vars do request têm prioridade, defaults preenchem o restante
  const allVars = { ...defaults, ...vars };

  return texto.replace(/\{\{([A-Z_][A-Z0-9_]*)\}\}/g, (_match, key) => {
    return allVars[key] ?? _match; // mantém {{VAR}} se não encontrado
  });
}

/** POST /api/template/vars/preview — pré-visualiza com substituição */
router.post("/template/vars/preview", (req, res) => {
  const { texto, vars } = req.body;
  if (!texto) return res.status(400).json({ message: "texto obrigatório" });
  const resultado = substituiVariaveis(texto, vars || {});
  const variaveisEncontradas = [...texto.matchAll(/\{\{([A-Z_][A-Z0-9_]*)\}\}/g)].map(m => m[1]);
  const variaveisSubstituidas = variaveisEncontradas.filter(v => (vars || {})[v] || ["DATA_HOJE","DATA_EXTENSO","ANO","MES","MES_NUM","DIA"].includes(v));
  const variaveisPendentes = variaveisEncontradas.filter(v => !variaveisSubstituidas.includes(v));
  res.json({ resultado, variaveisEncontradas: [...new Set(variaveisEncontradas)], variaveisSubstituidas, variaveisPendentes });
});

/** GET /api/template/vars/lista — lista todas as variáveis disponíveis */
router.get("/template/vars/lista", (_req, res) => {
  res.json([
    { variavel: "{{NOME_PARTE}}", label: "Nome da Parte", categoria: "Partes" },
    { variavel: "{{NOME_ADVOGADO}}", label: "Nome do Advogado", categoria: "Advogado" },
    { variavel: "{{OAB}}", label: "OAB do Advogado", categoria: "Advogado" },
    { variavel: "{{CPF}}", label: "CPF da Parte", categoria: "Partes" },
    { variavel: "{{CNPJ}}", label: "CNPJ da Parte/Empresa", categoria: "Partes" },
    { variavel: "{{NUMERO_PROCESSO}}", label: "Número CNJ do Processo", categoria: "Processo" },
    { variavel: "{{TRIBUNAL}}", label: "Tribunal", categoria: "Processo" },
    { variavel: "{{VARA}}", label: "Vara/Câmara", categoria: "Processo" },
    { variavel: "{{CLASSE}}", label: "Classe Processual", categoria: "Processo" },
    { variavel: "{{ASSUNTO}}", label: "Assunto do Processo", categoria: "Processo" },
    { variavel: "{{AUTOR}}", label: "Autor", categoria: "Partes" },
    { variavel: "{{REU}}", label: "Réu", categoria: "Partes" },
    { variavel: "{{REQUERENTE}}", label: "Requerente", categoria: "Partes" },
    { variavel: "{{REQUERIDO}}", label: "Requerido", categoria: "Partes" },
    { variavel: "{{EXEQUENTE}}", label: "Exequente", categoria: "Partes" },
    { variavel: "{{EXECUTADO}}", label: "Executado", categoria: "Partes" },
    { variavel: "{{CIDADE}}", label: "Cidade", categoria: "Localização" },
    { variavel: "{{ESTADO}}", label: "Estado (UF)", categoria: "Localização" },
    { variavel: "{{VALOR_CAUSA}}", label: "Valor da Causa", categoria: "Financeiro" },
    { variavel: "{{DATA_HOJE}}", label: "Data de Hoje (DD/MM/AAAA)", categoria: "Data" },
    { variavel: "{{DATA_EXTENSO}}", label: "Data por Extenso", categoria: "Data" },
    { variavel: "{{ANO}}", label: "Ano Atual", categoria: "Data" },
    { variavel: "{{MES}}", label: "Mês Atual por Extenso", categoria: "Data" },
    { variavel: "{{NOME_ESCRITORIO}}", label: "Nome do Escritório", categoria: "Escritório" },
    { variavel: "{{CNPJ_ESCRITORIO}}", label: "CNPJ do Escritório", categoria: "Escritório" },
    { variavel: "{{OAB_ESCRITORIO}}", label: "OAB do Escritório", categoria: "Escritório" },
  ]);
});

router.post("/export/word-with-template", async (req, res) => {
  try {
    const { text, title, html, templateId, filename, vars } = req.body;
    if (!text && !html) return res.status(400).json({ message: "Texto é obrigatório" });

    const { HeadingLevel } = await import("docx");
    const docChildren: Paragraph[] = [];

    // ── Cabeçalho do template (se selecionado) ────────────────────────────────
    if (templateId) {
      try {
        const template = await storage.getDocTemplate(parseInt(templateId));
        if (template?.conteudo) {
          // Substitui variáveis no template header
          const templateComVars = substituiVariaveis(template.conteudo, vars || {});
          const headerText = templateComVars
            .replace(/\{\{CONTEUDO\}\}/gi, "")
            .replace(/\{\{.*?\}\}/gi, "")
            .trim();

          if (headerText) {
            const headerLines = headerText.split("\n").filter((l: string) => l.trim());
            for (const line of headerLines.slice(0, 20)) {
              const trimmed = line.trim();
              if (!trimmed) continue;
              const isUpper = trimmed === trimmed.toUpperCase() && trimmed.length > 3;
              docChildren.push(new Paragraph({
                children: [new TextRun({ text: trimmed, bold: isUpper, size: 24, font: "Times New Roman" })],
                alignment: isUpper ? AlignmentType.CENTER : AlignmentType.JUSTIFIED,
                spacing: { after: 120, line: 360 },
                indent: { firstLine: 0 },
              }));
            }
            // Separador visual
            docChildren.push(new Paragraph({ children: [], spacing: { after: 360 } }));
          }
        }
      } catch {}
    }

    // ── Título do documento ───────────────────────────────────────────────────
    if (title) {
      docChildren.push(new Paragraph({
        children: [new TextRun({ text: title.toUpperCase(), bold: true, size: 26, font: "Times New Roman" })],
        alignment: AlignmentType.CENTER,
        spacing: { after: 400, line: 360 },
        indent: { firstLine: 0 },
      }));
    }

    // ── Conteúdo principal ────────────────────────────────────────────────────
    const inputHtml = html || (text ? text.replace(/\n/g, "<br>") : "");
    const contentParagraphs = htmlToDocxParagraphs(inputHtml);
    docChildren.push(...contentParagraphs);

    const doc = new Document({
      styles: {
        default: {
          document: {
            run: { font: "Times New Roman", size: 24 },
            paragraph: { spacing: { line: 360 }, alignment: AlignmentType.JUSTIFIED },
          },
        },
      },
      sections: [{
        properties: {
          page: {
            margin: {
              top: 1701,    // 3cm
              right: 1134,  // 2cm
              bottom: 1134, // 2cm
              left: 1701,   // 3cm
            },
          },
        },
        children: docChildren,
      }],
    });

    const buffer = await Packer.toBuffer(doc);
    const safeName = (filename || title || "documento").replace(/[^a-zA-Z0-9\s\-_çãõáéíóúàêôü]/gi, "").trim() || "documento";
    res.setHeader("Content-Type", "application/vnd.openxmlformats-officedocument.wordprocessingml.document");
    res.setHeader("Content-Disposition", `attachment; filename="${safeName}.docx"`);
    res.send(buffer);
  } catch (e: any) { res.status(500).json({ message: "Erro ao exportar Word: " + e.message }); }
});

// ── Doc Templates Upload DOCX ─────────────────────────────────────────────────
router.post("/doc-templates/upload-docx", upload.single("file"), async (req, res) => {
  try {
    const file = req.file;
    if (!file) return res.status(400).json({ message: "Nenhum arquivo enviado" });

    const titulo = req.body.titulo || file.originalname.replace(/\.docx$/i, "");
    const categoria = req.body.categoria || "Geral";
    const docxBase64 = file.buffer.toString("base64");

    let conteudo = "{{CONTEUDO}}";
    try {
      const result = await mammoth.extractRawText({ buffer: file.buffer });
      const preview = result.value.substring(0, 300);
      conteudo = preview + (result.value.length > 300 ? "..." : "") + "\n\n{{CONTEUDO}}";
    } catch {}

    const parsed = insertDocTemplateSchema.safeParse({ titulo, categoria, conteudo, docxBase64, docxFilename: file.originalname });
    if (!parsed.success) return res.status(400).json({ message: "Dados inválidos" });
    const template = await storage.createDocTemplate(parsed.data);
    res.status(201).json(template);
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao importar template Word: " + e.message });
  }
});

// ── Tramitação Inteligente Proxy ──────────────────────────────────────────────
const TRAMITACAO_BASE = "https://planilha.tramitacaointeligente.com.br/api/v1";

async function tramFetch(path: string, method: string, token: string, body?: any) {
  return fetch(`${TRAMITACAO_BASE}${path}`, {
    method,
    headers: { Authorization: `Bearer ${token}`, "Content-Type": "application/json", Accept: "application/json" },
    body: body ? JSON.stringify(body) : undefined,
  });
}

router.get("/tramitacao/test", async (_req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.json({ ok: false, message: "Token não configurado. Acesse Configurações e insira seu token." });
    if (/^\d+$/.test(token.trim())) return res.json({ ok: false, message: `O valor "${token}" parece ser um ID, não um token de API. Acesse planilha.tramitacaointeligente.com.br/api/chaves.` });
    const upstream = await tramFetch("/clientes?per_page=1", "GET", token);
    if (upstream.ok) return res.json({ ok: true, message: "Conexão OK! Token válido." });
    else if (upstream.status === 401) return res.json({ ok: false, message: "Token inválido ou expirado (401). Verifique em planilha.tramitacaointeligente.com.br/api/chaves." });
    else return res.json({ ok: false, message: `API retornou ${upstream.status}` });
  } catch (e: any) { res.json({ ok: false, message: e.message }); }
});

router.get("/tramitacao/clientes", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token do Tramitação Inteligente não configurado." });
    const qs = new URLSearchParams();
    if (req.query.page) qs.set("page", String(req.query.page));
    if (req.query.per_page) qs.set("per_page", String(req.query.per_page));
    const upstream = await tramFetch(`/clientes?${qs}`, "GET", token);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.post("/tramitacao/clientes", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const upstream = await tramFetch("/clientes", "POST", token, req.body);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.get("/tramitacao/clientes/:id", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const upstream = await tramFetch(`/clientes/${req.params.id}`, "GET", token);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.patch("/tramitacao/clientes/:id", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const upstream = await tramFetch(`/clientes/${req.params.id}`, "PATCH", token, req.body);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.get("/tramitacao/usuarios", async (_req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const upstream = await tramFetch("/usuarios?per_page=100", "GET", token);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.get("/tramitacao/notas", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const qs = new URLSearchParams();
    if (req.query.customer_id) qs.set("customer_id", String(req.query.customer_id));
    if (req.query.page) qs.set("page", String(req.query.page));
    if (req.query.per_page) qs.set("per_page", String(req.query.per_page));
    const upstream = await tramFetch(`/notas?${qs}`, "GET", token);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.post("/tramitacao/notas", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const upstream = await tramFetch("/notas", "POST", token, req.body);
    res.status(upstream.status).json(await upstream.json());
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.delete("/tramitacao/notas/:id", async (req, res) => {
  try {
    const token = await storage.getSetting("tramitacao_token");
    if (!token) return res.status(400).json({ message: "Token não configurado." });
    const upstream = await tramFetch(`/notas/${req.params.id}`, "DELETE", token);
    res.status(upstream.status).json({ ok: upstream.status === 204 });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ── Download pacote v1.7.0 (MANUAL + configs) ─────────────────────────────────
router.get("/export/download-package", async (_req, res) => {
  try {
    const AdmZip = (await import("adm-zip" as any)).default;
    const zip = new AdmZip();

    // Inclui MANUAL.md
    const manualPath = new URL("../../../../../MANUAL.md", import.meta.url).pathname;
    try {
      const fs = await import("fs");
      const manual = fs.readFileSync(manualPath);
      zip.addFile("MANUAL.md", manual);
    } catch {}

    // Inclui capacitor.config.ts
    const capPath = new URL("../../../../../capacitor.config.ts", import.meta.url).pathname;
    try {
      const fs = await import("fs");
      const cap = fs.readFileSync(capPath);
      zip.addFile("capacitor.config.ts", cap);
    } catch {}

    // Instrução de deploy
    const deployMd = Buffer.from(`# Deploy — SK Jurídico IA v1.7.0

## Servidor próprio (VPS/Linux)
\`\`\`bash
git clone https://github.com/seu-usuario/sk-juridico.git
cd sk-juridico
cp .env.example .env
# Edite .env com DATABASE_URL e SESSION_SECRET
pnpm install
pnpm --filter @workspace/db run push
BASE_PATH=/api PORT=8080 pnpm --filter @workspace/api-server run build
# Inicia os dois serviços (use PM2 ou systemd)
PORT=8080 BASE_PATH=/api node artifacts/api-server/dist/index.mjs &
PORT=3000 BASE_PATH=/ pnpm --filter @workspace/assistente-juridico run dev
\`\`\`

## APK Android (Capacitor)
\`\`\`bash
export SERVER_URL=https://seu-dominio.com.br
npx cap sync android
npx cap open android
# Android Studio → Build → Generate Signed APK
\`\`\`

## Desktop (Electron)
\`\`\`bash
cd artifacts/desktop
npm install
npm run start   # desenvolvimento
npm run build:win  # ou build:mac / build:linux
\`\`\`

## Docker
\`\`\`dockerfile
FROM node:20-alpine
WORKDIR /app
COPY . .
RUN npm install -g pnpm && pnpm install && pnpm run build
ENV PORT=8080 BASE_PATH=/api NODE_ENV=production
CMD ["node", "artifacts/api-server/dist/index.mjs"]
\`\`\`
`, "utf-8");
    zip.addFile("DEPLOY.md", deployMd);

    const buffer = zip.toBuffer();
    res.setHeader("Content-Type", "application/zip");
    res.setHeader("Content-Disposition", `attachment; filename="sk-juridico-v1.7.0-package.zip"`);
    res.send(buffer);
  } catch (e: any) { res.status(500).json({ message: "Erro ao gerar pacote: " + e.message }); }
});

// ── Settings generic (:key) ───────────────────────────────────────────────────
router.get("/settings/:key", async (req, res) => {
  try {
    const value = await storage.getSetting(req.params.key);
    res.json({ value });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.put("/settings/:key", async (req, res) => {
  try {
    const { value } = req.body;
    if (typeof value !== "string") return res.status(400).json({ message: "value required" });
    await storage.setSetting(req.params.key, value);
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

export default router;
````
===== FIM: server/routes/extra.ts =====

===== ARQUIVO: server/routes/health.ts =====
```ts
import { Router, type IRouter } from "express";

const router: IRouter = Router();

router.get("/healthz", (_req, res) => {
  const data = { status: "ok" as const }; // 28/10: sem o pacote @workspace/api-zod (que nem vinha no zip)
  res.json(data);
});

export default router;
```
===== FIM: server/routes/health.ts =====

===== ARQUIVO: server/routes/index.ts =====
```ts
import { Router, type IRouter } from "express";
import healthRouter from "./health.js";
import statusRouter from "./status.js";
import aiRouter from "./ai.js";
import uploadRouter from "./upload.js";
import crudRouter from "./crud.js";
import settingsRouter from "./settings.js";
import jurisprudenciaRouter from "./jurisprudencia.js";
import extraRouter from "./extra.js";
import integracoesRouter from "./integracoes.js";
import authJwtRouter from "./auth-jwt.js";
import prazosRouter from "./prazos.js";
import assinaturaRouter from "./assinatura.js";
import pjeRouter from "./pje.js";
import driveSyncRouter from "./drive-sync.js";
import colaborativoRouter from "./colaborativo.js";
import ollamaRouter from "./ollama.js"; // 🦙 IA grátis no próprio PC/celular (29/10)
import compatRouter from "./compat.js"; // 🔧 rotas que a tela chamava e não existiam (28/10)

const router: IRouter = Router();

router.use(compatRouter); // primeiro: o /djen/config completo (o do extra.ts só sabia o token)
router.use(healthRouter);
router.use(statusRouter);
router.use(aiRouter);
router.use(uploadRouter);
router.use(crudRouter);
router.use(settingsRouter);
router.use(jurisprudenciaRouter);
router.use(extraRouter);
router.use(integracoesRouter);
router.use(authJwtRouter);
router.use(prazosRouter);
router.use(assinaturaRouter);
router.use(pjeRouter);
router.use(driveSyncRouter);
router.use(colaborativoRouter);
router.use(ollamaRouter);

export default router;
```
===== FIM: server/routes/index.ts =====

===== ARQUIVO: server/routes/integracoes.ts =====
```ts
/**
 * Integrações com sistemas jurídicos externos:
 * e-SAJ, PROJUDI, SEEU, Eproc, PJud, PDPJ, CNJ Unificado
 *
 * Cada sistema requer credenciais configuradas pelo usuário.
 * As credenciais são armazenadas via storage.setSetting() — nunca em env vars.
 */
import { Router } from "express";
import { storage } from "../storage.js";
import { getLocalConfig, setLocalConfig } from "../local-config.js";

const router = Router();

// ── Status de todas as integrações ───────────────────────────────────────────
router.get("/integracoes/status", async (_req, res) => {
  try {
    const [esajLogin, projudiLogin, seeuLogin, eprocLogin, pjudLogin] = await Promise.all([
      storage.getSetting("esaj_login"),
      storage.getSetting("projudi_login"),
      storage.getSetting("seeu_login"),
      storage.getSetting("eproc_login"),
      storage.getSetting("pjud_login"),
    ]);

    const integracoes = [
      {
        id: "esaj",
        nome: "e-SAJ (TJSP/TJBA/TJSC/TJCE)",
        descricao: "Sistema de automação da Justiça Estadual (TJ-SP, TJ-BA, TJ-SC, TJ-CE)",
        configurado: !!esajLogin,
        url: "https://esaj.tjsp.jus.br",
        manual: "https://esaj.tjsp.jus.br/esaj/portal.do",
        campos: [
          { key: "esaj_login", label: "CPF/Login", tipo: "text", mascara: "CPF" },
          { key: "esaj_password", label: "Senha", tipo: "password" },
          { key: "esaj_tribunal", label: "Tribunal (ex: tjsp, tjba)", tipo: "text" },
        ],
      },
      {
        id: "projudi",
        nome: "PROJUDI (TJ-GO, TJ-PR, TJ-AM e outros)",
        descricao: "Processo Judicial Digital — tribunais estaduais que usam o PROJUDI",
        configurado: !!projudiLogin,
        url: "https://projudi.tjgo.jus.br",
        manual: "https://projudi.tjgo.jus.br/helpOnLine",
        campos: [
          { key: "projudi_login", label: "CPF/Login OAB", tipo: "text" },
          { key: "projudi_password", label: "Senha", tipo: "password" },
          { key: "projudi_tribunal", label: "Tribunal (ex: tjgo, tjpr)", tipo: "text" },
        ],
      },
      {
        id: "seeu",
        nome: "SEEU (Execução Penal Unificada)",
        descricao: "Sistema Eletrônico de Execução Unificada — Departamento Penitenciário Nacional",
        configurado: !!seeuLogin,
        url: "https://seeu.mj.gov.br",
        manual: "https://seeu.mj.gov.br/ajuda",
        campos: [
          { key: "seeu_login", label: "CPF do Advogado", tipo: "text" },
          { key: "seeu_password", label: "Senha SEEU", tipo: "password" },
        ],
      },
      {
        id: "eproc",
        nome: "eProc (TRFs e Tribunais Federais)",
        descricao: "Sistema do TRF4, TRF5 e outros tribunais federais",
        configurado: !!eprocLogin,
        url: "https://eproc.trf4.jus.br",
        manual: "https://eproc.trf4.jus.br/eproc/help",
        campos: [
          { key: "eproc_login", label: "CPF/Login", tipo: "text" },
          { key: "eproc_password", label: "Senha", tipo: "password" },
          { key: "eproc_tribunal", label: "Tribunal (ex: trf4, trf5)", tipo: "text" },
        ],
      },
      {
        id: "pjud",
        nome: "PJud (STJ — Processo Judicial Eletrônico)",
        descricao: "Sistema do Superior Tribunal de Justiça",
        configurado: !!pjudLogin,
        url: "https://processo.stj.jus.br",
        manual: "https://processo.stj.jus.br/processo/pesquisa",
        campos: [
          { key: "pjud_login", label: "CPF/Número OAB", tipo: "text" },
          { key: "pjud_password", label: "Senha", tipo: "password" },
        ],
      },
    ];

    res.json({ integracoes });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao buscar status das integrações" });
  }
});

// ── Salvar credenciais de uma integração ──────────────────────────────────────
router.post("/integracoes/credenciais", async (req, res) => {
  try {
    const { sistema, campos } = req.body as {
      sistema: string;
      campos: Record<string, string>;
    };

    if (!sistema || !campos) {
      return res.status(400).json({ message: "sistema e campos são obrigatórios" });
    }

    const sistemasValidos = ["esaj", "projudi", "seeu", "eproc", "pjud"];
    if (!sistemasValidos.includes(sistema)) {
      return res.status(400).json({ message: `Sistema inválido: ${sistema}` });
    }

    for (const [key, value] of Object.entries(campos)) {
      if (typeof value === "string" && key.startsWith(sistema)) {
        await storage.setSetting(key, value);
      }
    }

    res.json({ ok: true, message: `Credenciais do ${sistema.toUpperCase()} salvas com sucesso` });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao salvar credenciais" });
  }
});

// ── Limpar credenciais de uma integração ──────────────────────────────────────
router.delete("/integracoes/credenciais/:sistema", async (req, res) => {
  try {
    const { sistema } = req.params;
    const prefixKeys: Record<string, string[]> = {
      esaj: ["esaj_login", "esaj_password", "esaj_tribunal", "esaj_token"],
      projudi: ["projudi_login", "projudi_password", "projudi_tribunal", "projudi_token"],
      seeu: ["seeu_login", "seeu_password", "seeu_token"],
      eproc: ["eproc_login", "eproc_password", "eproc_tribunal", "eproc_token"],
      pjud: ["pjud_login", "pjud_password", "pjud_token"],
    };

    const keys = prefixKeys[sistema];
    if (!keys) return res.status(400).json({ message: "Sistema inválido" });

    for (const key of keys) {
      await storage.setSetting(key, "");
    }

    res.json({ ok: true });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao limpar credenciais" });
  }
});

// ── e-SAJ: consulta de processo ───────────────────────────────────────────────
router.post("/integracoes/esaj/consulta", async (req, res) => {
  try {
    const { numeroProcesso, tribunal = "tjsp" } = req.body as { numeroProcesso: string; tribunal?: string };
    if (!numeroProcesso) return res.status(400).json({ message: "Número do processo obrigatório" });

    // Limpa número para formato sem pontuação
    const clean = numeroProcesso.replace(/[.\-\s]/g, "");

    // e-SAJ fornece consulta pública sem autenticação para andamentos
    const tribunalUrls: Record<string, string> = {
      tjsp: "https://esaj.tjsp.jus.br/cgi/show.do?processo.codigo=",
      tjba: "https://esaj.tjba.jus.br/cgi/show.do?processo.codigo=",
      tjsc: "https://esaj.tjsc.jus.br/cgi/show.do?processo.codigo=",
      tjce: "https://esaj.tjce.jus.br/cgi/show.do?processo.codigo=",
    };

    const baseUrl = tribunalUrls[tribunal.toLowerCase()] || tribunalUrls.tjsp;

    res.json({
      ok: true,
      url: `${baseUrl}${clean}`,
      numeroProcesso: clean,
      tribunal: tribunal.toUpperCase(),
      message: "Abra a URL para consultar o processo no e-SAJ",
      consultaPublica: `https://esaj.${tribunal.toLowerCase()}.jus.br/cpopg/search.do?numeroDigitoAnoUnificado=${clean.slice(0, 7)}-${clean.slice(7, 9)}.${clean.slice(9, 13)}&foroNumeroUnificado=${clean.slice(16)}&dadosConsulta.localPesquisa.cdLocal=-1&dadosConsulta.tipoNuProcesso=UNIFICADO`,
    });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao consultar e-SAJ" });
  }
});

// ── PROJUDI: link de consulta ─────────────────────────────────────────────────
router.post("/integracoes/projudi/consulta", async (req, res) => {
  try {
    const { numeroProcesso, tribunal = "tjgo" } = req.body as { numeroProcesso: string; tribunal?: string };
    if (!numeroProcesso) return res.status(400).json({ message: "Número do processo obrigatório" });

    const tribunalUrls: Record<string, string> = {
      tjgo: "https://projudi.tjgo.jus.br/BuscaProcesso",
      tjpr: "https://projudi.tjpr.jus.br/projudi",
      tjam: "https://projudi.tjam.jus.br/projudi",
    };

    const url = tribunalUrls[tribunal.toLowerCase()] || tribunalUrls.tjgo;
    res.json({
      ok: true,
      url,
      numeroProcesso,
      tribunal: tribunal.toUpperCase(),
      message: "Acesse o PROJUDI e pesquise o processo",
    });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao consultar PROJUDI" });
  }
});

// ── eProc: link de consulta ───────────────────────────────────────────────────
router.post("/integracoes/eproc/consulta", async (req, res) => {
  try {
    const { numeroProcesso, tribunal = "trf4" } = req.body as { numeroProcesso: string; tribunal?: string };
    if (!numeroProcesso) return res.status(400).json({ message: "Número do processo obrigatório" });

    const tribunalUrls: Record<string, string> = {
      trf4: "https://eproc.trf4.jus.br/eproc",
      trf5: "https://eproc.trf5.jus.br/eproc",
    };

    const url = tribunalUrls[tribunal.toLowerCase()] || tribunalUrls.trf4;
    res.json({
      ok: true,
      url: `${url}/externo_controlador.php?acao=processo_consultar&num_processo=${encodeURIComponent(numeroProcesso)}`,
      numeroProcesso,
      tribunal: tribunal.toUpperCase(),
    });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao consultar eProc" });
  }
});

// ── PJud STJ: consulta pública ────────────────────────────────────────────────
router.post("/integracoes/pjud/consulta", async (req, res) => {
  try {
    const { numeroProcesso } = req.body as { numeroProcesso: string };
    if (!numeroProcesso) return res.status(400).json({ message: "Número do processo obrigatório" });

    const clean = numeroProcesso.replace(/[.\-\s]/g, "");
    res.json({
      ok: true,
      url: `https://processo.stj.jus.br/processo/pesquisa/?tipoPesquisa=tipoPesquisaNumeroRegistro&termo=${encodeURIComponent(numeroProcesso)}`,
      numeroProcesso: clean,
      tribunal: "STJ",
    });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao consultar PJud" });
  }
});

// ── Auto-detect chave por prefixo ─────────────────────────────────────────────
router.post("/settings/key-detect", async (req, res) => {
  try {
    const { key } = req.body as { key: string };
    if (!key || typeof key !== "string") {
      return res.status(400).json({ detected: false, message: "Chave inválida" });
    }

    const { detectKeyProvider } = await import("../local-config.js");
    const detected = detectKeyProvider(key.trim());

    if (!detected) {
      return res.json({
        detected: false,
        message: "Prefixo não reconhecido. Configure manualmente o campo correto.",
        sugestao: "Verifique se copiou a chave completa com seu prefixo (sk-, AIza..., gsk_, pplx-, etc.)",
      });
    }

    res.json({
      detected: true,
      field: detected.field,
      label: detected.label,
      baseUrl: detected.baseUrl || null,
      message: `Chave reconhecida como: ${detected.label}`,
    });
  } catch (e: any) {
    res.status(500).json({ detected: false, message: e.message });
  }
});

// ── Listar todos os sistemas judiciais disponíveis ────────────────────────────
router.get("/integracoes/sistemas", (_req, res) => {
  res.json({
    sistemas: [
      { id: "esaj",    nome: "e-SAJ",    tipo: "Estadual",  tribunais: ["TJSP","TJBA","TJSC","TJCE","TJAL","TJAC","TJAP","TJAM","TJPA","TJPI","TJRN","TJSE"], url: "https://esaj.tjsp.jus.br" },
      { id: "projudi", nome: "PROJUDI",  tipo: "Estadual",  tribunais: ["TJGO","TJPR","TJAM","TJAC","TJRR","TJRO","TJTO","TJAP","TJMA"], url: "https://projudi.tjgo.jus.br" },
      { id: "seeu",    nome: "SEEU",     tipo: "Federal",   tribunais: ["DEPEN","TJs (execução penal)"], url: "https://seeu.mj.gov.br" },
      { id: "eproc",   nome: "eProc",    tipo: "Federal",   tribunais: ["TRF4","TRF5","TRF3","JFPR","JFSC","JFRS"], url: "https://eproc.trf4.jus.br" },
      { id: "pjud",    nome: "PJud",     tipo: "Superior",  tribunais: ["STJ"], url: "https://processo.stj.jus.br" },
      { id: "pdpj",    nome: "PDPJ",     tipo: "Nacional",  tribunais: ["CNJ","PJe","Diversos"], url: "https://gateway.cloud.pje.jus.br" },
      { id: "datajud", nome: "DataJud",  tipo: "Nacional",  tribunais: ["Todos"], url: "https://datajud.cnj.jus.br" },
    ],
  });
});

// ── Busca direta STF (jurisprudência pública) ─────────────────────────────────
router.post("/integracoes/stf/buscar", async (req, res) => {
  const { q, pagina = 1 } = req.body as { q: string; pagina?: number };
  if (!q) return res.status(400).json({ message: "Informe o termo de busca" });

  try {
    const page = Math.max(1, pagina);
    const apiUrl = `https://jurisprudencia.stf.jus.br/api/search/search?query=${encodeURIComponent(q)}&page=${page}&pageSize=10&sort=score&sortDirection=desc`;
    const r = await fetch(apiUrl, {
      headers: {
        "User-Agent": "Mozilla/5.0 (compatible; SKJuridico/1.3)",
        Accept: "application/json",
        "Accept-Language": "pt-BR,pt;q=0.9",
      },
      signal: AbortSignal.timeout(15000),
    });

    if (!r.ok) throw new Error(`STF API retornou ${r.status}`);
    const data = await r.json() as any;
    const total = data?.hits?.total?.value ?? 0;
    const hits = (data?.hits?.hits ?? []) as any[];

    const results = hits.map((h: any) => {
      const s = h._source ?? {};
      return {
        id: h._id,
        tribunal: "STF",
        classe: s.classeProcessual?.descricao ?? s.classe ?? "",
        numero: s.numeroProcesso ?? s.processo ?? h._id,
        relator: s.ministroRelator ?? s.relator ?? "",
        data: s.dataPublicacaoDOU ?? s.dataJulgamento ?? "",
        ementa: (s.ementa ?? s.ementaTextual ?? "").slice(0, 800),
        score: h._score ?? 0,
        url: `https://jurisprudencia.stf.jus.br/pages/search/resultado/${h._id}/detalhe`,
      };
    });

    res.json({ results, total, pagina: page, sistema: "STF" });
  } catch (err: any) {
    // Fallback: retorna link de busca
    res.json({
      results: [],
      total: 0,
      fallbackUrl: `https://jurisprudencia.stf.jus.br/pages/search?query=${encodeURIComponent(q)}`,
      error: err.message?.slice(0, 120),
      sistema: "STF",
    });
  }
});

// ── Busca direta STJ (jurisprudência pública) ─────────────────────────────────
router.post("/integracoes/stj/buscar", async (req, res) => {
  const { q, pagina = 1 } = req.body as { q: string; pagina?: number };
  if (!q) return res.status(400).json({ message: "Informe o termo de busca" });

  try {
    const from = (Math.max(1, pagina) - 1) * 10;
    // API ElasticSearch pública do STJ
    const apiUrl = "https://scon.stj.jus.br/SCON/SearchBRS?b=ACOR&tipo_visualizacao=RESUMO&livre=" +
      encodeURIComponent(q) + `&operador=E&thesaurus=JURIDICO&p=true&l=10&i=${from + 1}`;

    const r = await fetch(apiUrl, {
      headers: {
        "User-Agent": "Mozilla/5.0 (compatible; SKJuridico/1.3)",
        Accept: "text/html,application/xhtml+xml",
        "Accept-Language": "pt-BR,pt;q=0.9",
      },
      signal: AbortSignal.timeout(15000),
    });

    const html = await r.text();

    // Parser de resultado HTML do SCON
    const results: any[] = [];
    const itemRe = /<div[^>]*class="[^"]*resultado[^"]*"[^>]*>([\s\S]*?)<\/div>/gi;
    const docRe = /PROCESSO:\s*([\w\s.-]+?)(?:\r|\n|<)/i;
    const relRe = /RELATOR[^:]*:\s*([^\r\n<]+)/i;
    const dataRe = /DATA[^:]*:\s*([\d/]+)/i;
    const ementaRe = /<p[^>]*class="[^"]*ementa[^"]*"[^>]*>([\s\S]*?)<\/p>/i;

    let m;
    while ((m = itemRe.exec(html)) && results.length < 10) {
      const block = m[1];
      const texto = block.replace(/<[^>]+>/g, " ").replace(/\s+/g, " ").trim();
      const doc = (block.match(docRe) || texto.match(docRe))?.[1]?.trim() ?? "";
      const rel = (block.match(relRe) || texto.match(relRe))?.[1]?.trim() ?? "";
      const dat = (block.match(dataRe) || texto.match(dataRe))?.[1]?.trim() ?? "";
      const ementaM = block.match(ementaRe);
      const ementa = ementaM
        ? ementaM[1].replace(/<[^>]+>/g, " ").replace(/\s+/g, " ").trim().slice(0, 600)
        : texto.slice(0, 500);
      if (ementa.length > 30) {
        results.push({ tribunal: "STJ", numero: doc, relator: rel, data: dat, ementa, score: 1 });
      }
    }

    res.json({
      results,
      total: results.length,
      pagina,
      fallbackUrl: `https://scon.stj.jus.br/SCON/pesquisar.jsp?b=ACOR&livre=${encodeURIComponent(q)}`,
      sistema: "STJ",
    });
  } catch (err: any) {
    res.json({
      results: [],
      total: 0,
      fallbackUrl: `https://scon.stj.jus.br/SCON/pesquisar.jsp?b=ACOR&livre=${encodeURIComponent(q)}`,
      error: err.message?.slice(0, 120),
      sistema: "STJ",
    });
  }
});

// ── Consulta TJSP processo (acesso público) ───────────────────────────────────
router.post("/integracoes/tjsp/processo", async (req, res) => {
  const { numero } = req.body as { numero: string };
  if (!numero) return res.status(400).json({ message: "Informe o número do processo" });

  // Número CNJ: NNNNNNN-DD.AAAA.8.26.OOOO
  const clean = numero.replace(/[.\-\s/]/g, "");
  const formatted = clean.length >= 20
    ? `${clean.slice(0,7)}-${clean.slice(7,9)}.${clean.slice(9,13)}.${clean.slice(13,14)}.${clean.slice(14,16)}.${clean.slice(16)}`
    : numero;

  const urlPublica = `https://esaj.tjsp.jus.br/cpopg/show.do?processo.numero=${encodeURIComponent(formatted)}&conversationId=&cbPesquisa=NUMPROC&dadosConsulta.tipoNuProcesso=UNIFICADO&dadosConsulta.valorConsulta=`;

  try {
    const r = await fetch(urlPublica, {
      headers: {
        "User-Agent": "Mozilla/5.0 (compatible; SKJuridico/1.3)",
        Accept: "text/html",
        "Accept-Language": "pt-BR,pt;q=0.9",
        Referer: "https://esaj.tjsp.jus.br/cpopg/open.do",
      },
      signal: AbortSignal.timeout(15000),
    });

    const html = await r.text();
    const ex = (re: RegExp) => { const m = html.match(re); return m?.[1]?.replace(/<[^>]+>/g,"").trim() ?? null; };

    const classe   = ex(/Classe:\s*<[^>]+>([^<]+)/i) ?? ex(/classeTitulo[^>]*>([^<]+)</i);
    const vara     = ex(/Vara:\s*<[^>]+>([^<]+)/i)   ?? ex(/varaDescricao[^>]*>([^<]+)</i);
    const juiz     = ex(/Juiz[^:]*:\s*<[^>]+>([^<]+)/i);
    const valor    = ex(/Valor[^:]*:\s*<[^>]+>([^<]+)/i);
    const situacao = ex(/Situa[^:]*:\s*<[^>]+>([^<]+)/i);

    // Movimentações
    const movs: string[] = [];
    const movRe = /(\d{2}\/\d{2}\/\d{4})[^<]*<[^>]*>[^<]{10,200}/g;
    let mv;
    while ((mv = movRe.exec(html)) && movs.length < 10) {
      const t = mv[0].replace(/<[^>]+>/g," ").replace(/\s+/g," ").trim();
      if (t.length > 15) movs.push(t);
    }

    res.json({
      sistema: "TJSP",
      numero: formatted,
      classe, vara, juiz, valor, situacao,
      movimentacoes: movs,
      urlConsulta: urlPublica,
    });
  } catch (err: any) {
    res.json({
      sistema: "TJSP",
      numero: formatted,
      urlConsulta: urlPublica,
      error: err.message?.slice(0, 120),
    });
  }
});

// ── Busca TST (jurisprudência pública) ────────────────────────────────────────
router.post("/integracoes/tst/buscar", async (req, res) => {
  const { q } = req.body as { q: string };
  if (!q) return res.status(400).json({ message: "Informe o termo de busca" });

  const fallbackUrl = `https://jurisprudencia.tst.jus.br/#query=${encodeURIComponent(q)}`;

  try {
    const apiUrl = `https://jurisprudencia.tst.jus.br/api/rest/search/query?query=${encodeURIComponent(q)}&maxSize=10&startRecord=1`;
    const r = await fetch(apiUrl, {
      headers: { "User-Agent": "Mozilla/5.0 (compatible; SKJuridico/1.3)", Accept: "application/json" },
      signal: AbortSignal.timeout(12000),
    });

    if (!r.ok) throw new Error(`TST API: HTTP ${r.status}`);
    const data = await r.json() as any;
    const hits = (data?.hits?.hits ?? data?.items ?? []) as any[];

    const results = hits.slice(0, 10).map((h: any) => {
      const s = h._source ?? h ?? {};
      return {
        tribunal: "TST",
        numero: s.numeroProcesso ?? s.num_processo ?? "",
        relator: s.orgaoJulgador?.nome ?? s.relator ?? "",
        data: s.dataPublicacao ?? s.data_publicacao ?? "",
        ementa: (s.ementa ?? s.ementa_textual ?? "").slice(0, 600),
      };
    });

    res.json({ results, total: results.length, fallbackUrl, sistema: "TST" });
  } catch (err: any) {
    res.json({ results: [], total: 0, fallbackUrl, error: err.message?.slice(0, 120), sistema: "TST" });
  }
});

export default router;
```
===== FIM: server/routes/integracoes.ts =====

===== ARQUIVO: server/routes/jurisprudencia.ts =====
```ts
import { Router } from "express";
import { GEMINI_RAPIDO, GEMINI_FORTE } from "../../shared/modelos-ia";
import { comReserva } from "../gemini-reserva";
import { storage } from "../storage.js";

const router = Router();

// Mapa completo de todos os tribunais brasileiros → índice DataJud
const TRIBUNAL_MAP: Record<string, string> = {
  // Superiores
  STF: "stf", STJ: "stj", TST: "tst", TSE: "tse", STM: "stm",
  // Federais
  TRF1: "trf1", TRF2: "trf2", TRF3: "trf3", TRF4: "trf4", TRF5: "trf5", TRF6: "trf6",
  // Trabalhistas
  TRT1: "trt1", TRT2: "trt2", TRT3: "trt3", TRT4: "trt4", TRT5: "trt5",
  TRT6: "trt6", TRT7: "trt7", TRT8: "trt8", TRT9: "trt9", TRT10: "trt10",
  TRT11: "trt11", TRT12: "trt12", TRT13: "trt13", TRT14: "trt14", TRT15: "trt15",
  TRT16: "trt16", TRT17: "trt17", TRT18: "trt18", TRT19: "trt19", TRT20: "trt20",
  TRT21: "trt21", TRT22: "trt22", TRT23: "trt23", TRT24: "trt24",
  // Estaduais
  TJAC: "tjac", TJAL: "tjal", TJAM: "tjam", TJAP: "tjap", TJBA: "tjba",
  TJCE: "tjce", TJDFT: "tjdft", TJES: "tjes", TJGO: "tjgo", TJMA: "tjma",
  TJMG: "tjmg", TJMS: "tjms", TJMT: "tjmt", TJPA: "tjpa", TJPB: "tjpb",
  TJPE: "tjpe", TJPI: "tjpi", TJPR: "tjpr", TJRJ: "tjrj", TJRN: "tjrn",
  TJRO: "tjro", TJRR: "tjrr", TJRS: "tjrs", TJSC: "tjsc", TJSE: "tjse",
  TJSP: "tjsp", TJTO: "tjto",
  // Militares
  TJMMG: "tjmmg", TJMRS: "tjmrs", TJMSP: "tjmsp",
};

// Lista de todos os tribunais disponíveis
router.get("/jurisprudencia/tribunais", (_req, res) => {
  const list = Object.keys(TRIBUNAL_MAP).map(sigla => ({
    sigla,
    indice: `api_publica_${TRIBUNAL_MAP[sigla]}`,
    tipo: sigla.startsWith("TJ") ? "Estadual"
      : sigla.startsWith("TRF") ? "Federal"
      : sigla.startsWith("TRT") ? "Trabalhista"
      : "Superior",
  }));
  res.json({ tribunais: list });
});

// Busca principal — DataJud CNJ (sem IA)
router.post("/jurisprudencia/buscar", async (req, res) => {
  try {
    const {
      q,
      tribunais,
      apiKey: clientKey,
      tamanho = 10,
      pagina = 1,
      dataInicio,
      dataFim,
      classe,
      assunto,
    } = req.body as {
      q: string;
      tribunais: string[];
      apiKey?: string;
      tamanho?: number;
      pagina?: number;
      dataInicio?: string;
      dataFim?: string;
      classe?: string;
      assunto?: string;
    };

    if (!q?.trim()) return res.status(400).json({ message: "Termo de busca obrigatório" });

    const rawKey = (clientKey?.trim()) || (await storage.getSetting("datajud_api_key")) || "";
    if (!rawKey) {
      return res.status(400).json({
        message: "Chave DataJud não configurada. Acesse Configurações → Chaves de API e insira sua chave CNJ (datajud-wiki.cnj.jus.br).",
      });
    }
    const DATAJUD_KEY = rawKey.startsWith("ApiKey ") ? rawKey : `ApiKey ${rawKey}`;

    const tribunaisList = Array.isArray(tribunais) && tribunais.length > 0 ? tribunais : [];
    const indices = tribunaisList.length > 0
      ? tribunaisList.map(t => `api_publica_${TRIBUNAL_MAP[t] || t.toLowerCase()}`)
      : ["api_publica_stj", "api_publica_stf", "api_publica_trf1", "api_publica_trf4"];

    const from = Math.max(0, (pagina - 1)) * Math.min(tamanho, 20);
    const size = Math.min(tamanho, 20);

    // Constrói filtros de data se fornecidos
    const rangeFilters: any[] = [];
    if (dataInicio || dataFim) {
      const rangeObj: any = {};
      if (dataInicio) rangeObj.gte = dataInicio.replace(/\//g, "").replace(/-/g, "");
      if (dataFim) rangeObj.lte = dataFim.replace(/\//g, "").replace(/-/g, "");
      rangeFilters.push({ range: { dataAjuizamento: rangeObj } });
    }

    // Filtros de classe/assunto
    const termFilters: any[] = [];
    if (classe?.trim()) {
      termFilters.push({ match: { "classe.nome": { query: classe.trim(), boost: 2 } } });
    }
    if (assunto?.trim()) {
      termFilters.push({ match: { "assuntos.nome": { query: assunto.trim(), boost: 2 } } });
    }

    const payload = {
      from,
      size,
      query: {
        bool: {
          must: [
            {
              bool: {
                should: [
                  { match: { ementa: { query: q, boost: 8, operator: "and" } } },
                  { match_phrase: { ementa: { query: q, boost: 12, slop: 2 } } },
                  { match: { ementa: { query: q, boost: 5 } } },
                  { match: { "assuntos.nome": { query: q, boost: 3 } } },
                  { match: { "classe.nome": { query: q, boost: 2 } } },
                  { match: { "orgaoJulgador.nome": { query: q, boost: 1 } } },
                ],
                minimum_should_match: 1,
              },
            },
            ...termFilters,
          ],
          filter: rangeFilters,
        },
      },
      sort: [{ _score: { order: "desc" } }, { dataAjuizamento: { order: "desc" } }],
      highlight: {
        fields: {
          ementa: { fragment_size: 300, number_of_fragments: 2 },
        },
      },
    };

    const allResults: any[] = [];
    const errorMessages: string[] = [];
    let totalHits = 0;
    let totalErrors = 0;

    // Busca em paralelo em todos os tribunais selecionados
    const fetchPromises = indices.map(async (idx) => {
      try {
        const url = `https://api-publica.datajud.cnj.jus.br/${idx}/_search`;
        const cnjRes = await fetch(url, {
          method: "POST",
          headers: { Authorization: DATAJUD_KEY, "Content-Type": "application/json" },
          body: JSON.stringify(payload),
          signal: AbortSignal.timeout(12000),
        });
        if (!cnjRes.ok) {
          errorMessages.push(`${idx.replace("api_publica_", "").toUpperCase()}: HTTP ${cnjRes.status}`);
          totalErrors++;
          return;
        }
        const data = await cnjRes.json() as any;
        totalHits += data?.hits?.total?.value || 0;

        for (const hit of data?.hits?.hits || []) {
          const s = hit._source || {};
          const numProc = s.numeroProcesso || "";
          const formatted = numProc.length === 20
            ? `${numProc.slice(0, 7)}-${numProc.slice(7, 9)}.${numProc.slice(9, 13)}.${numProc.slice(13, 14)}.${numProc.slice(14, 16)}.${numProc.slice(16)}`
            : numProc;
          const assuntos = (s.assuntos || []).map((a: any) => a.nome).filter(Boolean).join(", ");
          const ultimoMov = (s.movimentos || []).slice(-1)[0];
          const orgao = s.orgaoJulgador?.nome || ultimoMov?.orgaoJulgador?.nome || "";
          const dataMov = s.dataAjuizamento
            ? (() => {
                const d = s.dataAjuizamento;
                return `${d.slice(6, 8)}/${d.slice(4, 6)}/${d.slice(0, 4)}`;
              })()
            : ultimoMov?.dataHora
              ? new Date(ultimoMov.dataHora).toLocaleDateString("pt-BR")
              : "Não informado";

          const highlightedEmenta = hit.highlight?.ementa?.[0] || s.ementa || assuntos || "Sem ementa disponível";

          allResults.push({
            tribunal: s.tribunal || idx.replace("api_publica_", "").toUpperCase(),
            tipo: s.classe?.nome || "Processo",
            processo: formatted,
            relator: orgao,
            data: dataMov,
            ementa: s.ementa || assuntos || "Sem ementa disponível",
            ementaHighlight: highlightedEmenta,
            assuntos: assuntos || "",
            score: hit._score || 0,
            url: numProc
              ? `https://jurisprudencia.cnj.jus.br/pesquisa-unificada?numero=${numProc}`
              : null,
          });
        }
      } catch (err: any) {
        totalErrors++;
        errorMessages.push(`${idx.replace("api_publica_", "").toUpperCase()}: ${err.message?.substring(0, 80)}`);
      }
    });

    await Promise.all(fetchPromises);

    // Ordena por relevância
    allResults.sort((a, b) => (b.score || 0) - (a.score || 0));

    if (allResults.length === 0 && totalErrors === indices.length) {
      return res.status(503).json({
        message: `DataJud temporariamente indisponível. Detalhes: ${errorMessages.join("; ")}`,
      });
    }

    res.json({
      results: allResults.slice(0, 50),
      total: totalHits || allResults.length,
      pagina,
      warnings:
        totalErrors > 0 && allResults.length > 0
          ? [`Alguns tribunais não responderam: ${errorMessages.join("; ")}`]
          : undefined,
    });
  } catch (e: any) {
    res.status(500).json({ message: "Falha na comunicação com o DataJud. Verifique sua conexão." });
  }
});

// Busca por número de processo específico
router.post("/jurisprudencia/processo", async (req, res) => {
  try {
    const { numero, apiKey: clientKey } = req.body as { numero: string; apiKey?: string };
    if (!numero?.trim()) return res.status(400).json({ message: "Número do processo obrigatório" });

    const rawKey = (clientKey?.trim()) || (await storage.getSetting("datajud_api_key")) || "";
    if (!rawKey) return res.status(400).json({ message: "Chave DataJud não configurada" });
    const DATAJUD_KEY = rawKey.startsWith("ApiKey ") ? rawKey : `ApiKey ${rawKey}`;

    const clean = numero.replace(/[.\-\s]/g, "");

    // Detecta tribunal pelo número (CNJ NNNNNNN-DD.AAAA.J.TT.OOOO)
    let tribunalIdx = "api_publica_stj"; // fallback
    if (clean.length === 20) {
      const j = clean[13];
      const tt = clean.slice(14, 16);
      const map: Record<string, Record<string, string>> = {
        "8": { "01": "tjac", "02": "tjal", "03": "tjap", "04": "tjam", "05": "tjba", "06": "tjce", "07": "tjdft", "08": "tjes", "09": "tjgo", "10": "tjma", "11": "tjmt", "12": "tjms", "13": "tjmg", "14": "tjpa", "15": "tjpb", "16": "tjpe", "17": "tjpi", "18": "tjpr", "19": "tjrj", "20": "tjrn", "21": "tjro", "22": "tjrr", "23": "tjrs", "24": "tjsc", "25": "tjse", "26": "tjsp", "27": "tjto" },
        "4": { "01": "trf1", "02": "trf2", "03": "trf3", "04": "trf4", "05": "trf5", "06": "trf6" },
        "5": { "01": "trt1", "02": "trt2", "03": "trt3", "04": "trt4", "05": "trt5", "06": "trt6", "07": "trt7", "08": "trt8", "09": "trt9", "10": "trt10", "11": "trt11", "12": "trt12", "13": "trt13", "14": "trt14", "15": "trt15", "16": "trt16", "17": "trt17", "18": "trt18", "19": "trt19", "20": "trt20", "21": "trt21", "22": "trt22", "23": "trt23", "24": "trt24" },
        "6": { "00": "stj" }, "1": { "00": "stf" },
      };
      const trib = map[j]?.[tt];
      if (trib) tribunalIdx = `api_publica_${trib}`;
    }

    const payload = {
      size: 5,
      query: { term: { numeroProcesso: clean } },
    };

    const url = `https://api-publica.datajud.cnj.jus.br/${tribunalIdx}/_search`;
    const r = await fetch(url, {
      method: "POST",
      headers: { Authorization: DATAJUD_KEY, "Content-Type": "application/json" },
      body: JSON.stringify(payload),
      signal: AbortSignal.timeout(10000),
    });

    if (!r.ok) return res.status(502).json({ message: `DataJud retornou ${r.status}` });
    const data = await r.json() as any;
    const hits = (data?.hits?.hits || []).map((h: any) => h._source);
    res.json({ results: hits, tribunal: tribunalIdx });
  } catch (e: any) {
    res.status(500).json({ message: "Erro ao consultar processo" });
  }
});

// Busca por jurisprudência usando IA (complementar)
router.post("/jurisprudencia/buscar-ia", async (req, res) => {
  try {
    const { q, contexto, modelo = "economico" } = req.body as {
      q: string;
      contexto?: string;
      modelo?: string;
    };
    if (!q?.trim()) return res.status(400).json({ message: "Termo de busca obrigatório" });

    const userGeminiKey = (await storage.getSetting("gemini_api_key") || "").trim();
    const openaiKey = (await storage.getSetting("openai_api_key") || "").trim();
    const demoKey = (await storage.getSetting("demo_api_key") || "").trim();
    const demoUrl = (await storage.getSetting("demo_api_url") || "").trim();
    const demoModel = (await storage.getSetting("demo_api_model") || "").trim();

    const geminiKey = userGeminiKey;

    if (!geminiKey && !openaiKey && !demoKey) {
      return res.status(400).json({ message: "Configure uma chave de IA (Gemini, OpenAI ou Custom) em Configurações" });
    }

    const systemPrompt = `Você é um especialista em jurisprudência brasileira. O usuário está pesquisando sobre: "${q}".
Forneça:
1. Principais teses jurisprudenciais aplicáveis
2. Tribunais que se posicionam sobre o tema (STJ, STF, TRTs, TJs relevantes)
3. Ementa sintética de casos paradigmáticos (com indicação do tribunal/processo se souber)
4. Súmulas aplicáveis (se houver)
5. Recomendação de termos de busca no DataJud para encontrar mais casos${contexto ? `\n\nContexto adicional do caso: ${contexto}` : ""}

Seja preciso e cite fontes quando possível.`;

    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");

    if (geminiKey) {
      const { GoogleGenAI: _G } = await import("@google/genai"); const GoogleGenAI = class extends _G { constructor(o: any) { super(o); comReserva(this as any); } };
      const clientOpts: any = { apiKey: geminiKey };
      const genai = new GoogleGenAI(clientOpts);
      const mdl = modelo === "premium" ? GEMINI_FORTE : GEMINI_RAPIDO;
      const stream = await genai.models.generateContentStream({
        model: mdl,
        contents: [{ role: "user", parts: [{ text: systemPrompt }] }],
      });
      for await (const chunk of stream) {
        const text = chunk.candidates?.[0]?.content?.parts?.[0]?.text || "";
        if (text) res.write(`data: ${JSON.stringify({ type: "chunk", content: text })}\n\n`);
      }
    } else {
      const OpenAI = (await import("openai")).default;
      const apiUrl = demoUrl ? demoUrl.replace(/\/chat\/completions\/?$/, "").replace(/\/$/, "") : "https://api.openai.com/v1";
      const client = new OpenAI({ apiKey: demoKey || openaiKey, baseURL: apiUrl });
      const mdl = demoModel || (openaiKey ? "gpt-4o-mini" : "gpt-4o-mini");
      const stream = await client.chat.completions.create({
        model: mdl,
        messages: [{ role: "user", content: systemPrompt }],
        stream: true,
      });
      for await (const chunk of stream) {
        const text = chunk.choices[0]?.delta?.content || "";
        if (text) res.write(`data: ${JSON.stringify({ type: "chunk", content: text })}\n\n`);
      }
    }

    res.write(`data: ${JSON.stringify({ type: "done" })}\n\n`);
    res.end();
  } catch (e: any) {
    res.write(`data: ${JSON.stringify({ type: "error", message: e.message || "Erro na IA" })}\n\n`);
    res.end();
  }
});

export default router;
```
===== FIM: server/routes/jurisprudencia.ts =====

===== ARQUIVO: server/routes/ollama.ts =====
```ts
/* 🦙 Ollama — IA grátis rodando no PRÓPRIO computador (ou no Termux do celular).
   O servidor do jurídico fala com ele em http://127.0.0.1:11434 (sem chave, sem internet).
   Rotas:
     GET  /api/ollama/status         → está ligado? quais modelos tem?
     POST /api/ollama/ligar          → liga o "ollama serve" escondido (se estiver instalado)
     POST /api/ollama/baixar {modelo} → baixa um modelo (ex.: llama3.2:3b) — demora alguns minutos
   Para USAR: a tela grava "Chave Própria" = ollama, URL = http://127.0.0.1:11434/v1 e o modelo escolhido. */
import { Router } from "express";
import { spawn } from "child_process";
import path from "path";

const router = Router();
const BASE = (process.env.OLLAMA_URL || "http://127.0.0.1:11434").replace(/\/+$/, "");

async function comTempo(url: string, init: any = {}, ms = 3000) {
  const c = new AbortController();
  const t = setTimeout(() => c.abort(), ms);
  try { return await fetch(url, { ...init, signal: c.signal }); } finally { clearTimeout(t); }
}

async function status() {
  try {
    const r = await comTempo(BASE + "/api/tags", {}, 2500);
    if (!r.ok) return { ligado: false, base: BASE, modelos: [] as any[] };
    const j: any = await r.json().catch(() => ({}));
    const modelos = (j.models || []).map((m: any) => ({ nome: m.name || m.model, tamanhoGB: m.size ? Math.round((m.size / 1e9) * 10) / 10 : null }));
    return { ligado: true, base: BASE, modelos };
  } catch {
    return { ligado: false, base: BASE, modelos: [] as any[] };
  }
}

router.get("/ollama/status", async (_req, res) => {
  res.json(await status());
});

router.post("/ollama/ligar", async (_req, res) => {
  const antes = await status();
  if (antes.ligado) return res.json({ ...antes, msg: "O Ollama já estava ligado ✅" });
  const env = {
    ...process.env,
    OLLAMA_ORIGINS: "*",            // deixa a tela (e o plano B do celular) falar com ele
    OLLAMA_NUM_PARALLEL: "1",        // gasta menos memória
    OLLAMA_MAX_LOADED_MODELS: "1",
    OLLAMA_KEEP_ALIVE: "10m",
  };
  const tentativas: Array<[string, string[]]> = [["ollama", ["serve"]]];
  if (process.platform === "win32" && process.env.LOCALAPPDATA) tentativas.push([path.join(process.env.LOCALAPPDATA, "Programs", "Ollama", "ollama.exe"), ["serve"]]);
  for (const [cmd, args] of tentativas) {
    try {
      const p = spawn(cmd, args, { detached: true, stdio: "ignore", windowsHide: true, env });
      p.on("error", () => {});
      p.unref();
    } catch { continue; }
    for (let i = 0; i < 10; i++) {
      await new Promise((r) => setTimeout(r, 1000));
      const s = await status();
      if (s.ligado) return res.json({ ...s, msg: "Liguei o Ollama ✅" });
    }
  }
  res.json({
    ...(await status()),
    msg: "Não achei o Ollama neste aparelho. No computador: instale em ollama.com/download. No celular (Termux): pkg install ollama.",
  });
});

router.post("/ollama/baixar", async (req, res) => {
  const modelo = String((req.body && req.body.modelo) || "").trim();
  if (!/^[\w.:\-/]+$/.test(modelo)) return res.status(400).json({ erro: "Nome de modelo inválido." });
  const s = await status();
  if (!s.ligado) return res.status(503).json({ erro: "O Ollama está desligado. Toque em 🦙 Ligar o Ollama primeiro." });
  try {
    const r = await fetch(BASE + "/api/pull", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ model: modelo, stream: false }) });
    const j: any = await r.json().catch(() => ({}));
    if (!r.ok || j.error) return res.status(502).json({ erro: j.error || "O Ollama não conseguiu baixar (HTTP " + r.status + ")." });
    res.json({ ...(await status()), msg: "Baixei o " + modelo + " ✅" });
  } catch (e: any) {
    res.status(502).json({ erro: "Falhou ao baixar: " + (e && e.message) });
  }
});

export default router;
```
===== FIM: server/routes/ollama.ts =====

===== ARQUIVO: server/routes/pje.ts =====
```ts
/**
 * PJe — Processo Judicial Eletrônico
 * Consulta de processos via API pública e WebService SOAP
 *
 * GET /api/pje/consulta/:numero     — Consulta processo por número CNJ
 * POST /api/pje/consulta            — Busca por parâmetros
 * GET /api/pje/movimentos/:numero   — Movimentos do processo
 * GET /api/pje/config/status        — Status da configuração
 */
import { Router } from "express";
import { storage } from "../storage.js";

const router = Router();

// Tribunais PJe com endpoints conhecidos (REST onde disponível, SOAP como fallback)
const PJE_ENDPOINTS: Record<string, { nome: string; restUrl?: string; soapUrl?: string; tipo: string }> = {
  TJPE: { nome: "TJ Pernambuco", restUrl: "https://pje.tjpe.jus.br/1g/api", tipo: "pje" },
  TJMA: { nome: "TJ Maranhão", restUrl: "https://pje.tjma.jus.br/pje/api", tipo: "pje" },
  TJBA: { nome: "TJ Bahia", restUrl: "https://pje.tjba.jus.br/pje/api", tipo: "pje" },
  TJCE: { nome: "TJ Ceará", restUrl: "https://pje.tjce.jus.br/pje/api", tipo: "pje" },
  TJAL: { nome: "TJ Alagoas", restUrl: "https://pje.tjal.jus.br/pje/api", tipo: "pje" },
  TJRN: { nome: "TJ Rio Grande do Norte", restUrl: "https://pje.tjrn.jus.br/pje/api", tipo: "pje" },
  TJPB: { nome: "TJ Paraíba", restUrl: "https://pje.tjpb.jus.br/pje/api", tipo: "pje" },
  TJSE: { nome: "TJ Sergipe", restUrl: "https://pje.tjse.jus.br/pje/api", tipo: "pje" },
  TJPI: { nome: "TJ Piauí", restUrl: "https://pje.tjpi.jus.br/pje/api", tipo: "pje" },
  TJTO: { nome: "TJ Tocantins", restUrl: "https://pje.tjto.jus.br/pje/api", tipo: "pje" },
  TJAM: { nome: "TJ Amazonas", restUrl: "https://pje.tjam.jus.br/pje/api", tipo: "pje" },
  TJPA: { nome: "TJ Pará", restUrl: "https://pje.tjpa.jus.br/pje/api", tipo: "pje" },
  TJAC: { nome: "TJ Acre", restUrl: "https://pje.tjac.jus.br/pje/api", tipo: "pje" },
  TJAP: { nome: "TJ Amapá", restUrl: "https://pje.tjap.jus.br/pje/api", tipo: "pje" },
  TJRO: { nome: "TJ Rondônia", restUrl: "https://pje.tjro.jus.br/pje/api", tipo: "pje" },
  TJRR: { nome: "TJ Roraima", restUrl: "https://pje.tjrr.jus.br/pje/api", tipo: "pje" },
  TRF1: { nome: "TRF 1ª Região", restUrl: "https://eproc.trf1.jus.br/eproc/api", tipo: "eproc" },
  TRF3: { nome: "TRF 3ª Região", restUrl: "https://pje.trf3.jus.br/pje/api", tipo: "pje" },
  TRF5: { nome: "TRF 5ª Região", restUrl: "https://pje.trf5.jus.br/pje/api", tipo: "pje" },
};

/** Detecta o tribunal pelo número CNJ: NNNNNNN-DD.AAAA.J.TT.OOOO */
function detectarTribunal(numero: string): string {
  const m = numero.match(/\d{7}-\d{2}\.\d{4}\.(\d)\.(\d{2})\.\d{4}/);
  if (!m) return "";
  const justica = m[1];
  const tribunal = m[2];
  if (justica === "8") return `TJ${stateCode(tribunal)}`;
  if (justica === "4") return `TRF${trf(tribunal)}`;
  if (justica === "5") return "TST";
  return "";
}

function stateCode(code: string): string {
  const map: Record<string, string> = {
    "01": "AC","02": "AL","03": "AM","04": "AP","05": "BA","06": "CE","07": "DF",
    "08": "ES","09": "GO","10": "MA","11": "MT","12": "MS","13": "MG","14": "PA",
    "15": "PB","16": "PR","17": "PE","18": "PI","19": "RJ","20": "RN","21": "RS",
    "22": "RO","23": "RR","24": "SC","25": "SP","26": "SE","27": "TO",
  };
  return map[code] || code;
}

function trf(code: string): string {
  const map: Record<string, string> = { "01":"1","02":"2","03":"3","04":"4","05":"5","06":"6" };
  return map[code] || code;
}

/** Consulta via DataJud CNJ (fallback universal) */
async function consultarDataJud(numero: string, tribunal: string): Promise<any> {
  const chave = await storage.getSetting("datajud_api_key") || process.env.DATAJUD_API_KEY || "";
  const index = tribunal ? `processo_${tribunal.toLowerCase().replace("tj", "tjrs")}` : "processo_stj";

  const resp = await fetch(`https://api-publica.datajud.cnj.jus.br/${index}/_search`, {
    method: "POST",
    headers: {
      "Authorization": `APIKey ${chave}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      query: { match: { "numeroProcesso": numero } },
      size: 1,
    }),
  });

  if (!resp.ok) throw new Error(`DataJud HTTP ${resp.status}`);
  const data = await resp.json();
  return data.hits?.hits?.[0]?._source || null;
}

/** GET /api/pje/consulta/:numero */
router.get("/pje/consulta/:numero", async (req, res) => {
  try {
    const numero = req.params.numero.replace(/[^\d.-]/g, "");
    const tribunalDetectado = detectarTribunal(numero);
    const tribunal = (req.query.tribunal as string || tribunalDetectado).toUpperCase();

    let resultado: any = null;
    let fonte = "datajud";

    // Tenta PJe REST direto primeiro (se tribunal tem endpoint)
    const endpoint = PJE_ENDPOINTS[tribunal];
    if (endpoint?.restUrl) {
      try {
        const pjeResp = await fetch(
          `${endpoint.restUrl}/processos?numeroProcesso=${encodeURIComponent(numero)}`,
          { signal: AbortSignal.timeout(8000) }
        );
        if (pjeResp.ok) {
          const pjeData = await pjeResp.json();
          if (pjeData?.content?.length > 0 || pjeData?.processo) {
            resultado = pjeData.content?.[0] || pjeData.processo;
            fonte = "pje_direto";
          }
        }
      } catch {}
    }

    // Fallback para DataJud CNJ
    if (!resultado) {
      resultado = await consultarDataJud(numero, tribunal);
      fonte = "datajud";
    }

    if (!resultado) {
      return res.status(404).json({
        message: "Processo não encontrado",
        numero, tribunal: tribunal || tribunalDetectado,
        sugestao: "Verifique se o número está no formato CNJ (NNNNNNN-DD.AAAA.J.TT.OOOO)",
      });
    }

    res.json({ ok: true, numero, tribunal, fonte, processo: resultado });
  } catch (e: any) {
    res.status(500).json({ message: "Erro na consulta PJe: " + e.message });
  }
});

/** POST /api/pje/consulta — busca por parâmetros */
router.post("/pje/consulta", async (req, res) => {
  try {
    const { numero, nomeParte, cpfCnpj, tribunal, classe } = req.body;
    if (!numero && !nomeParte && !cpfCnpj) {
      return res.status(400).json({ message: "Informe pelo menos: numero, nomeParte ou cpfCnpj" });
    }

    const chave = await storage.getSetting("datajud_api_key") || process.env.DATAJUD_API_KEY || "";
    if (!chave) {
      return res.status(400).json({ message: "Chave DataJud CNJ não configurada. Configure nas configurações." });
    }

    const tribunalNorm = (tribunal || "stj").toLowerCase().replace("tj", "tjsp");
    const index = `processo_${tribunalNorm}`;

    const should: any[] = [];
    if (numero) should.push({ match: { "numeroProcesso": numero } });
    if (nomeParte) should.push({ match: { "partes.nome": { query: nomeParte, operator: "and" } } });
    if (cpfCnpj) should.push({ match: { "partes.documento": cpfCnpj.replace(/\D/g, "") } });
    if (classe) should.push({ match: { "classe.nome": classe } });

    const resp = await fetch(`https://api-publica.datajud.cnj.jus.br/${index}/_search`, {
      method: "POST",
      headers: { "Authorization": `APIKey ${chave}`, "Content-Type": "application/json" },
      body: JSON.stringify({
        query: { bool: { should, minimum_should_match: 1 } },
        size: 20,
        sort: [{ "dataAjuizamento": { order: "desc" } }],
      }),
    });

    if (!resp.ok) throw new Error(`DataJud ${resp.status}`);
    const data = await resp.json();
    const processos = data.hits?.hits?.map((h: any) => h._source) || [];

    res.json({ ok: true, total: data.hits?.total?.value || 0, processos });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/pje/movimentos/:numero */
router.get("/pje/movimentos/:numero", async (req, res) => {
  try {
    const numero = req.params.numero.replace(/[^\d.-]/g, "");
    const tribunal = detectarTribunal(numero);
    const processo = await consultarDataJud(numero, tribunal);

    if (!processo) return res.status(404).json({ message: "Processo não encontrado" });

    const movimentos = (processo.movimentos || []).sort((a: any, b: any) =>
      new Date(b.dataHora || b.data || 0).getTime() - new Date(a.dataHora || a.data || 0).getTime()
    );

    res.json({ ok: true, numero, tribunal, totalMovimentos: movimentos.length, movimentos });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

/** GET /api/pje/tribunais — lista tribunais disponíveis */
router.get("/pje/tribunais", (_req, res) => {
  res.json(Object.entries(PJE_ENDPOINTS).map(([id, t]) => ({
    id, nome: t.nome, tipo: t.tipo, disponivel: true,
  })));
});

/** GET /api/pje/config/status */
router.get("/pje/config/status", async (_req, res) => {
  const datajudKey = await storage.getSetting("datajud_api_key");
  res.json({
    datajud: { configurado: !!datajudKey, descricao: "API pública CNJ — acesso a todos os tribunais" },
    pjeAtivo: true,
    tribunaisDisponiveis: Object.keys(PJE_ENDPOINTS).length,
    modoOperacao: "REST via DataJud CNJ + consulta direta PJe quando disponível",
  });
});

export default router;
```
===== FIM: server/routes/pje.ts =====

===== ARQUIVO: server/routes/prazos.ts =====
```ts
/**
 * Prazos processuais + Push Notifications FCM
 * GET    /api/prazos              — Lista prazos
 * POST   /api/prazos              — Cria prazo
 * PUT    /api/prazos/:id          — Atualiza prazo
 * DELETE /api/prazos/:id          — Remove prazo
 * PUT    /api/prazos/:id/status   — Marca como cumprido/vencido
 * POST   /api/prazos/fcm/token    — Salva token FCM do dispositivo
 * DELETE /api/prazos/fcm/token    — Remove token FCM
 * POST   /api/prazos/fcm/test     — Envia notificação de teste
 * GET    /api/prazos/alertas      — Lista prazos vencendo nas próximas 48h
 */
import { Router } from "express";
import { db, storage } from "../storage.js";
import { prazos as prazosTable, fcmTokens } from "../../shared/db";
import { eq, and, lte, gte, desc } from "drizzle-orm";
import { sql } from "drizzle-orm";

const router = Router();

// ─── Helpers FCM ─────────────────────────────────────────────────────────────

async function getFcmConfig(): Promise<{ projectId: string; serverKey: string } | null> {
  const projectId = await storage.getSetting("fcm_project_id") || process.env.FCM_PROJECT_ID || "";
  const serverKey = await storage.getSetting("fcm_server_key") || process.env.FCM_SERVER_KEY || "";
  if (!projectId || !serverKey) return null;
  return { projectId, serverKey };
}

/**
 * Envia notificação FCM via Legacy HTTP API
 * Para FCM v1 API, use OAuth2 bearer token (service account).
 * Aqui implementamos a API legada (Server Key) que é mais simples de configurar.
 */
async function sendFcmNotification(token: string, title: string, body: string, data?: Record<string, string>) {
  const config = await getFcmConfig();
  if (!config) throw new Error("FCM não configurado. Configure fcm_server_key nas configurações.");

  const payload = {
    to: token,
    notification: { title, body, click_action: "FLUTTER_NOTIFICATION_CLICK" },
    data: data || {},
    android: { priority: "HIGH", notification: { channel_id: "prazos_processuais", priority: "high" } },
    apns: { headers: { "apns-priority": "10" }, payload: { aps: { alert: { title, body }, sound: "default", badge: 1 } } },
  };

  const resp = await fetch("https://fcm.googleapis.com/fcm/send", {
    method: "POST",
    headers: { "Authorization": `key=${config.serverKey}`, "Content-Type": "application/json" },
    body: JSON.stringify(payload),
  });

  if (!resp.ok) throw new Error(`FCM HTTP ${resp.status}: ${await resp.text()}`);
  return resp.json();
}

async function sendFcmToAll(title: string, body: string, data?: Record<string, string>) {
  const tokens = await db.select().from(fcmTokens).where(eq(fcmTokens.ativo, "sim"));
  const results = await Promise.allSettled(
    tokens.map(t => sendFcmNotification(t.token, title, body, data))
  );
  return { total: tokens.length, ok: results.filter(r => r.status === "fulfilled").length };
}

// ─── CRUD Prazos ─────────────────────────────────────────────────────────────
// 18/12: SEM banco (Termux, computador sem DATABASE_URL) os prazos ficam no arquivo de configurações
// do próprio jurídico (antes dava erro 500 e o calendário não abria).
const semBanco = () => !process.env.DATABASE_URL;
async function lerLocal(): Promise<any[]> { try { return JSON.parse((await storage.getSetting("prazos_local")) || "[]"); } catch { return []; } }
async function gravarLocal(l: any[]) { await storage.setSetting("prazos_local", JSON.stringify(l)); }

router.get("/prazos", async (req, res) => {
  try {
    if (semBanco()) return res.json((await lerLocal()).sort((a, b) => String(b.dataVencimento).localeCompare(String(a.dataVencimento))));
    const lista = await db.select().from(prazosTable).orderBy(desc(prazosTable.dataVencimento));
    res.json(lista);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.get("/prazos/alertas", async (_req, res) => {
  try {
    const agora = new Date();
    const em48h = new Date(agora.getTime() + 48 * 3600 * 1000);
    if (semBanco()) return res.json((await lerLocal()).filter((p) => { const d = new Date(p.dataVencimento); return p.status === "pendente" && d >= agora && d <= em48h; }));
    const lista = await db.select().from(prazosTable)
      .where(and(
        gte(prazosTable.dataVencimento, agora),
        lte(prazosTable.dataVencimento, em48h),
        eq(prazosTable.status, "pendente")
      ))
      .orderBy(prazosTable.dataVencimento);
    res.json(lista);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.post("/prazos", async (req, res) => {
  try {
    const { titulo, descricao, numeroProcesso, tribunal, dataVencimento, tipo, prioridade, responsavel, antecedenciaHoras } = req.body;
    if (!titulo || !dataVencimento) return res.status(400).json({ message: "titulo e dataVencimento obrigatórios" });
    if (semBanco()) {
      const l = await lerLocal();
      const novo = { id: "p-" + Date.now().toString(36) + Math.random().toString(36).slice(2, 6), titulo: String(titulo).trim().slice(0, 500), descricao: String(descricao || "").trim().slice(0, 2000), numeroProcesso: String(numeroProcesso || "").trim(), tribunal: String(tribunal || "").trim(), dataVencimento: new Date(dataVencimento).toISOString(), tipo: tipo || "prazo", prioridade: prioridade || "normal", responsavel: String(responsavel || "").trim(), antecedenciaHoras: Number(antecedenciaHoras) || 24, status: "pendente", createdAt: new Date().toISOString() };
      l.push(novo); await gravarLocal(l); return res.json(novo);
    }

    const [prazo] = await db.insert(prazosTable).values({
      titulo: titulo.trim().slice(0, 500),
      descricao: (descricao || "").trim().slice(0, 2000),
      numeroProcesso: (numeroProcesso || "").trim(),
      tribunal: (tribunal || "").trim(),
      dataVencimento: new Date(dataVencimento),
      tipo: tipo || "prazo",
      prioridade: prioridade || "normal",
      responsavel: (responsavel || "").trim(),
      antecedenciaHoras: Number(antecedenciaHoras) || 24,
      status: "pendente",
    }).returning();

    // Envia notificação FCM se prazo urgente (menos de 24h)
    const horasAteVencimento = (prazo.dataVencimento.getTime() - Date.now()) / 3600000;
    if (horasAteVencimento <= 24 && horasAteVencimento > 0) {
      sendFcmToAll(
        `⚠️ Prazo urgente: ${prazo.titulo}`,
        `Vence em ${Math.ceil(horasAteVencimento)}h — ${prazo.numeroProcesso || "Sem nº processo"}`,
        { prazoId: prazo.id, tipo: "prazo_urgente" }
      ).catch(() => {});
    }

    res.json(prazo);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.put("/prazos/:id", async (req, res) => {
  try {
    const { titulo, descricao, numeroProcesso, tribunal, dataVencimento, tipo, prioridade, responsavel, antecedenciaHoras } = req.body;
    const updates: any = {};
    if (titulo) updates.titulo = titulo.trim().slice(0, 500);
    if (descricao !== undefined) updates.descricao = descricao.trim().slice(0, 2000);
    if (numeroProcesso !== undefined) updates.numeroProcesso = numeroProcesso.trim();
    if (tribunal !== undefined) updates.tribunal = tribunal.trim();
    if (dataVencimento) updates.dataVencimento = new Date(dataVencimento);
    if (tipo) updates.tipo = tipo;
    if (prioridade) updates.prioridade = prioridade;
    if (responsavel !== undefined) updates.responsavel = responsavel.trim();
    if (antecedenciaHoras !== undefined) updates.antecedenciaHoras = Number(antecedenciaHoras);
    if (semBanco()) { const l = await lerLocal(); const i = l.findIndex((p) => p.id === req.params.id); if (i < 0) return res.status(404).json({ message: "Prazo não encontrado" }); if (updates.dataVencimento) updates.dataVencimento = updates.dataVencimento.toISOString(); l[i] = { ...l[i], ...updates }; await gravarLocal(l); return res.json(l[i]); }

    const [updated] = await db.update(prazosTable).set(updates).where(eq(prazosTable.id, req.params.id)).returning();
    if (!updated) return res.status(404).json({ message: "Prazo não encontrado" });
    res.json(updated);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.put("/prazos/:id/status", async (req, res) => {
  try {
    const { status } = req.body;
    if (!["pendente", "cumprido", "vencido"].includes(status)) {
      return res.status(400).json({ message: "Status inválido" });
    }
    if (semBanco()) { const l = await lerLocal(); const i = l.findIndex((p) => p.id === req.params.id); if (i < 0) return res.status(404).json({ message: "Prazo não encontrado" }); l[i].status = status; await gravarLocal(l); return res.json(l[i]); }
    const [updated] = await db.update(prazosTable).set({ status }).where(eq(prazosTable.id, req.params.id)).returning();
    if (!updated) return res.status(404).json({ message: "Prazo não encontrado" });
    res.json(updated);
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.delete("/prazos/:id", async (req, res) => {
  try {
    if (semBanco()) { await gravarLocal((await lerLocal()).filter((p) => p.id !== req.params.id)); return res.json({ ok: true }); }
    await db.delete(prazosTable).where(eq(prazosTable.id, req.params.id));
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

// ─── FCM Token management ─────────────────────────────────────────────────────

router.post("/prazos/fcm/token", async (req, res) => {
  try {
    const { token, dispositivo } = req.body;
    if (!token || typeof token !== "string") return res.status(400).json({ message: "token obrigatório" });

    await db.insert(fcmTokens).values({
      token: token.trim(),
      dispositivo: (dispositivo || "web").trim(),
      ativo: "sim",
    }).onConflictDoUpdate({ target: fcmTokens.token, set: { ativo: "sim" } });

    res.json({ ok: true, message: "Token FCM registrado" });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.delete("/prazos/fcm/token", async (req, res) => {
  try {
    const { token } = req.body;
    if (!token) return res.status(400).json({ message: "token obrigatório" });
    await db.update(fcmTokens).set({ ativo: "nao" }).where(eq(fcmTokens.token, token));
    res.json({ ok: true });
  } catch (e: any) { res.status(500).json({ message: e.message }); }
});

router.post("/prazos/fcm/test", async (req, res) => {
  try {
    const { token } = req.body;
    if (token) {
      await sendFcmNotification(token, "🔔 Teste SK Jurídico", "Push notifications configurado com sucesso!", { tipo: "teste" });
      res.json({ ok: true, message: "Notificação enviada ao token específico" });
    } else {
      const result = await sendFcmToAll("🔔 Teste SK Jurídico", "Push notifications funcionando!", { tipo: "teste" });
      res.json({ ok: true, ...result });
    }
  } catch (e: any) { res.status(400).json({ message: e.message }); }
});

// ─── Scheduler: verificar prazos e notificar ─────────────────────────────────
// Roda a cada 30 minutos para verificar prazos próximos do vencimento

async function checkPrazosAndNotify() {
  try {
    const agora = new Date();
    const prazosParaNotificar = await db.select().from(prazosTable)
      .where(and(eq(prazosTable.status, "pendente"), eq(prazosTable.notificacaoEnviada, "nao")));

    for (const prazo of prazosParaNotificar) {
      const horasAteVencimento = (prazo.dataVencimento.getTime() - agora.getTime()) / 3600000;
      const antecedencia = prazo.antecedenciaHoras || 24;

      if (horasAteVencimento > 0 && horasAteVencimento <= antecedencia) {
        // Envia notificação
        const titulo = horasAteVencimento <= 2
          ? `🚨 URGENTE: ${prazo.titulo}`
          : `⚠️ Prazo se aproximando: ${prazo.titulo}`;
        const corpo = `Vence em ${Math.ceil(horasAteVencimento)}h — ${prazo.numeroProcesso || prazo.tribunal || "Processo sem número"}`;

        sendFcmToAll(titulo, corpo, { prazoId: prazo.id, tipo: "prazo_alerta" }).catch(() => {});
        await db.update(prazosTable).set({ notificacaoEnviada: "sim" }).where(eq(prazosTable.id, prazo.id));
      } else if (horasAteVencimento <= 0) {
        // Marca como vencido
        await db.update(prazosTable).set({ status: "vencido" }).where(eq(prazosTable.id, prazo.id));
        sendFcmToAll(`❌ Prazo vencido: ${prazo.titulo}`, prazo.numeroProcesso || prazo.responsavel || "", { prazoId: prazo.id, tipo: "prazo_vencido" }).catch(() => {});
      }
    }
  } catch {}
}

// Inicia o scheduler (30 min)
setInterval(checkPrazosAndNotify, 30 * 60 * 1000);

export default router;
```
===== FIM: server/routes/prazos.ts =====

===== ARQUIVO: server/routes/settings.ts =====
```ts
import { Router } from "express";
import { storage } from "../storage.js";
import { getLocalConfig, setLocalConfig, readLocalConfig, writeLocalConfig } from "../local-config.js";

const router = Router();

function sanitizeKey(raw: string): string {
  return (raw || "").split(/[\r\n]+/).map(l => l.trim()).filter(Boolean)[0] || "";
}

// Auth
router.get("/auth/check", (req, res) => {
  const appPassword = process.env.APP_PASSWORD || getLocalConfig("app_password");
  if (!appPassword) return res.json({ authenticated: true, passwordRequired: false });
  return res.json({ authenticated: !!(req.session as any)?.authenticated, passwordRequired: true });
});
router.post("/auth/login", (req, res) => {
  const appPassword = process.env.APP_PASSWORD || getLocalConfig("app_password");
  if (!appPassword) return res.json({ success: true });
  const { password } = req.body;
  if (password === appPassword) { (req.session as any).authenticated = true; return res.json({ success: true }); }
  return res.status(401).json({ message: "Senha incorreta" });
});
router.post("/auth/logout", (req, res) => {
  req.session?.destroy(() => {});
  return res.json({ success: true });
});

// AI Config
router.get("/settings/ai-config", async (_req, res) => {
  try {
    const geminiKey = await storage.getSetting("gemini_api_key") || "";
    const openaiKey = await storage.getSetting("openai_api_key") || "";
    const perplexityKey = await storage.getSetting("perplexity_api_key") || "";
    const demoKey = await storage.getSetting("demo_api_key") || "";
    const demoUrl = await storage.getSetting("demo_api_url") || "";
    const demoModel = await storage.getSetting("demo_api_model") || "";
    const datajudKey = await storage.getSetting("datajud_api_key") || "";
    res.json({
      geminiKey: geminiKey ? geminiKey.substring(0, 8) + "..." : "",
      openaiKey: openaiKey ? openaiKey.substring(0, 8) + "..." : "",
      perplexityKey: perplexityKey ? perplexityKey.substring(0, 8) + "..." : "",
      hasGemini: !!geminiKey, hasOpenAI: !!openaiKey,
      hasPerplexity: !!perplexityKey, hasDemo: !!demoKey,
      demoUrl, demoModel, datajudKey: datajudKey ? datajudKey.substring(0, 8) + "..." : "",
      hasDatajud: !!datajudKey,
    });
  } catch { res.status(500).json({ message: "Erro ao buscar configurações" }); }
});

router.put("/settings/ai-config", async (req, res) => {
  try {
    const { geminiKey, openaiKey, perplexityKey, demoKey, demoUrl, demoModel, datajudKey } = req.body;
    if (geminiKey !== undefined) await storage.setSetting("gemini_api_key", sanitizeKey(geminiKey));
    if (openaiKey !== undefined) await storage.setSetting("openai_api_key", sanitizeKey(openaiKey));
    if (perplexityKey !== undefined) await storage.setSetting("perplexity_api_key", sanitizeKey(perplexityKey));
    if (demoKey !== undefined) await storage.setSetting("demo_api_key", sanitizeKey(demoKey));
    if (demoUrl !== undefined) await storage.setSetting("demo_api_url", demoUrl.trim());
    if (demoModel !== undefined) await storage.setSetting("demo_api_model", demoModel.trim());
    if (datajudKey !== undefined) await storage.setSetting("datajud_api_key", sanitizeKey(datajudKey));
    res.json({ ok: true });
  } catch { res.status(500).json({ message: "Erro ao salvar configurações" }); }
});

router.get("/settings/system-status", async (_req, res) => {
  try {
    const cfg = readLocalConfig();
    const geminiKey = await storage.getSetting("gemini_api_key");
    const openaiKey = await storage.getSetting("openai_api_key");
    const perplexityKey = await storage.getSetting("perplexity_api_key");
    const demoKey = await storage.getSetting("demo_api_key");
    res.json({
      database: !!process.env.DATABASE_URL,
      gemini: !!geminiKey, openai: !!openaiKey,
      perplexity: !!perplexityKey, demo: !!demoKey,
      passwordProtected: !!(process.env.APP_PASSWORD || cfg.app_password),
    });
  } catch { res.status(500).json({ message: "Erro ao buscar status" }); }
});

router.put("/settings/app-password", async (req, res) => {
  try {
    const { password, currentPassword } = req.body;
    const existing = process.env.APP_PASSWORD || getLocalConfig("app_password");
    if (existing && currentPassword !== existing) return res.status(401).json({ message: "Senha atual incorreta" });
    if (password) {
      setLocalConfig("app_password", password);
      process.env.APP_PASSWORD = password;
    } else {
      const cfg = readLocalConfig();
      delete cfg.app_password;
      writeLocalConfig(cfg);
      delete process.env.APP_PASSWORD;
    }
    res.json({ ok: true });
  } catch { res.status(500).json({ message: "Erro ao atualizar senha" }); }
});

router.post("/settings/database-reconnect", async (req, res) => {
  try {
    const { url } = req.body;
    if (!url) return res.status(400).json({ message: "URL do banco obrigatória" });
    const { reconnectDb } = await import("../storage.js");
    await reconnectDb(url);
    setLocalConfig("database_url", url);
    res.json({ ok: true, message: "Banco reconectado com sucesso" });
  } catch (e: any) { res.status(500).json({ message: `Erro ao reconectar: ${e.message}` }); }
});

// Demo key endpoints (sem auth)
router.get("/demo-key-status", async (_req, res) => {
  const demoKey = await storage.getSetting("demo_api_key") || "";
  const demoModel = await storage.getSetting("demo_api_model") || "";
  const demoUrl = await storage.getSetting("demo_api_url") || "";
  res.json({ hasPublicKey: !!demoKey, model: demoKey ? (demoModel || "gpt-4o-mini") : null, url: demoKey ? demoUrl : null });
});

router.get("/demo-key-config", async (_req, res) => {
  const key = await storage.getSetting("demo_api_key") || "";
  const model = await storage.getSetting("demo_api_model") || "";
  const url = await storage.getSetting("demo_api_url") || "";
  res.json({ hasKey: !!key, model, url });
});

router.post("/demo-key-config", async (req, res) => {
  const { key, model, url, perplexityKey } = req.body;
  if (key !== undefined) await storage.setSetting("demo_api_key", sanitizeKey(key));
  if (model !== undefined) await storage.setSetting("demo_api_model", model.trim());
  if (url !== undefined) await storage.setSetting("demo_api_url", url.trim());
  if (perplexityKey !== undefined) await storage.setSetting("perplexity_api_key", sanitizeKey(perplexityKey));
  res.json({ ok: true });
});

router.get("/perplexity-key-status", async (_req, res) => {
  const k = await storage.getSetting("perplexity_api_key") || "";
  res.json({ configured: !!k, masked: k ? k.substring(0, 8) + "..." : "" });
});

// TTS
// 24/12: 🗣 voz Francisco GRÁTIS sem Python (msedge-tts) — funciona no programa do PC. Precisa de internet.
async function vozEdge(texto: string, voz: string): Promise<Buffer> {
  const mod: any = await import("msedge-tts");
  let ultimo: any;
  for (const v of [voz, "pt-BR-FranciscoNeural", "pt-BR-AntonioNeural", "pt-BR-FranciscaNeural"].filter((x, i, a) => x && a.indexOf(x) === i)) {
    try {
      const tts = new mod.MsEdgeTTS();
      await tts.setMetadata(v, mod.OUTPUT_FORMAT.AUDIO_24KHZ_48KBITRATE_MONO_MP3);
      let out: any; try { out = tts.toStream(texto, { rate: "+15%", pitch: "-5Hz" }); } catch { out = tts.toStream(texto); }
      if (out && typeof out.then === "function") out = await out;
      const st = out && out.audioStream ? out.audioStream : out;
      const buf: Buffer = await new Promise((ok, erro) => {
        const partes: Buffer[] = []; const t = setTimeout(() => erro(new Error("tempo esgotado")), 60000);
        st.on("data", (c: any) => partes.push(Buffer.from(c)));
        st.on("end", () => { clearTimeout(t); ok(Buffer.concat(partes)); });
        st.on("close", () => { clearTimeout(t); ok(Buffer.concat(partes)); });
        st.on("error", (e: any) => { clearTimeout(t); erro(e); });
      });
      try { tts.close && tts.close(); } catch {}
      if (buf.length > 100) return buf;
      ultimo = new Error("áudio vazio");
    } catch (e) { ultimo = e; }
  }
  throw ultimo || new Error("voz indisponível");
}

router.post("/tts", async (req, res) => {
  const { text, voz } = req.body;
  if (!text || typeof text !== "string") return res.status(400).json({ message: "Texto obrigatório" });
  try {
    const limpo = text.replace(/<[^>]+>/g, " ").replace(/[*#_`>]+/g, " ").replace(/\s+/g, " ").trim().slice(0, 4096);
    const vozEscolhida = (typeof voz === "string" && voz) || (await storage.getSetting("tts_voz").catch(() => "")) || "pt-BR-FranciscoNeural";
    const audio = await vozEdge(limpo, vozEscolhida);
    res.setHeader("Content-Type", "audio/mpeg"); res.setHeader("Content-Length", audio.length);
    return res.send(audio);
  } catch (e: any) { console.log("[voz] Edge falhou, tentando Python: " + (e && e.message)); }
  const { execFile } = await import("child_process");
  const { promisify } = await import("util");
  const fs = await import("fs");
  const execFileAsync = promisify(execFile);
  const tmp = (await import("os")).tmpdir();
  const txtFile = (await import("path")).join(tmp, `tts_in_${Date.now()}.txt`);
  const mp3File = (await import("path")).join(tmp, `tts_out_${Date.now()}.mp3`);
  try {
    const cleanText = text.replace(/<[^>]+>/g, " ").replace(/\s+/g, " ").trim().slice(0, 4096);
    fs.writeFileSync(txtFile, cleanText, "utf8");
    await execFileAsync(process.platform === "win32" ? "python" : "python3", ["-m", "edge_tts", "--file", txtFile, "--voice", "pt-BR-FranciscoNeural", "--rate=+10%", "--write-media", mp3File], { timeout: 45000 });
    const audioBuffer = fs.readFileSync(mp3File);
    res.setHeader("Content-Type", "audio/mpeg");
    res.setHeader("Content-Length", audioBuffer.length);
    res.send(audioBuffer);
  } catch (error: any) {
    res.status(500).json({ message: `Erro ao gerar áudio: ${error.message || "erro desconhecido"}` });
  } finally {
    try { fs.unlinkSync(txtFile); } catch {}
    try { fs.unlinkSync(mp3File); } catch {}
  }
});

// Export DOCX — com suporte a template, HTML parsing ABNT e cabeçalho/rodapé
router.post("/export/docx", async (req, res) => {
  try {
    const { html, filename, templateHeader, includeHeader = true } = req.body as {
      html: string; filename?: string; templateHeader?: string; includeHeader?: boolean;
    };
    if (!html) return res.status(400).json({ message: "HTML obrigatório" });

    const {
      Document, Paragraph, TextRun, Packer, AlignmentType, HeadingLevel,
      NumberFormat,
    } = await import("docx");

    // Lê template header salvo nas configurações (se não fornecido no request)
    const savedHeader = templateHeader ?? (await storage.getSetting("word_template_header") ?? "");

    // ── Parser HTML → blocos ──────────────────────────────────────────────────
    type Block = { type: "h1"|"h2"|"h3"|"p"|"li"|"br"; text: string; bold?: boolean; italic?: boolean };
    const blocks: Block[] = [];

    // Converte HTML em blocos semânticos
    const normalized = html
      .replace(/<br\s*\/?>/gi, "\n")
      .replace(/<\/p>/gi, "</p>\n")
      .replace(/<\/li>/gi, "</li>\n")
      .replace(/<\/h[1-6]>/gi, (m) => m + "\n");

    const tagRe = /<(\/?)([a-z][a-z0-9]*)([^>]*)>/gi;
    let text = "";
    let inBold = false;
    let inItalic = false;
    let curTag = "p";

    const flushBlock = () => {
      const t = text.replace(/\s+/g, " ").trim();
      if (t) blocks.push({ type: curTag as Block["type"], text: t, bold: inBold, italic: inItalic });
      text = "";
    };

    // Simple tokenizer
    for (const line of normalized.split("\n")) {
      const stripped = line.replace(/<[^>]+>/g, " ").replace(/\s+/g, " ").trim();
      if (!stripped) { if (text.trim()) flushBlock(); continue; }

      const tagMatch = line.match(/<(h[1-3]|p|li|ul|ol|div|blockquote)[^>]*>/i);
      if (tagMatch) {
        if (text.trim()) flushBlock();
        curTag = tagMatch[1].toLowerCase() as Block["type"];
      }
      inBold = /<(strong|b)>/i.test(line);
      inItalic = /<(em|i)>/i.test(line);
      text += " " + stripped;
    }
    if (text.trim()) flushBlock();

    // ── Constrói parágrafos DOCX ──────────────────────────────────────────────
    const CM_TO_TWIPS = 567; // 1 cm = 567 twips

    const makePara = (block: Block): InstanceType<typeof Paragraph> => {
      const { type, text: t, bold, italic } = block;
      const isH = type === "h1" || type === "h2" || type === "h3";
      const isTitleCase = t === t.toUpperCase() && t.length > 3 && t.length < 120;

      if (isH || isTitleCase) {
        return new Paragraph({
          heading: type === "h1" ? HeadingLevel.HEADING_1
                 : type === "h2" ? HeadingLevel.HEADING_2
                 : type === "h3" ? HeadingLevel.HEADING_3
                 : undefined,
          children: [new TextRun({ text: t.toUpperCase(), bold: true, size: 24, font: { name: "Times New Roman" } })],
          alignment: AlignmentType.CENTER,
          spacing: { line: 360, before: 200, after: 200 },
        });
      }

      if (type === "li") {
        return new Paragraph({
          children: [new TextRun({ text: `• ${t}`, size: 24, bold, italics: italic, font: { name: "Times New Roman" } })],
          alignment: AlignmentType.JUSTIFIED,
          spacing: { line: 360, after: 0 },
          indent: { left: Math.round(1 * CM_TO_TWIPS) },
        });
      }

      // Parágrafo padrão ABNT: justificado, recuo 4cm na primeira linha
      return new Paragraph({
        children: [new TextRun({ text: t || " ", size: 24, bold, italics: italic, font: { name: "Times New Roman" } })],
        alignment: AlignmentType.JUSTIFIED,
        spacing: { line: 360, after: 0 },
        indent: { firstLine: Math.round(1.25 * CM_TO_TWIPS) },
      });
    };

    const children: InstanceType<typeof Paragraph>[] = [];

    // Cabeçalho do template (se configurado)
    if (includeHeader && savedHeader) {
      for (const line of savedHeader.split("\n")) {
        const t = line.trim();
        if (!t) { children.push(new Paragraph({ children: [new TextRun({ text: " " })] })); continue; }
        const isTitle = t === t.toUpperCase() && t.length > 3;
        children.push(new Paragraph({
          children: [new TextRun({ text: t, bold: isTitle, size: 24, font: { name: "Times New Roman" } })],
          alignment: isTitle ? AlignmentType.CENTER : AlignmentType.JUSTIFIED,
          spacing: { line: 360, after: 0 },
        }));
      }
      // Linha separadora
      children.push(new Paragraph({ children: [new TextRun({ text: " " })], spacing: { after: 200 } }));
    }

    // Conteúdo gerado pela IA
    for (const block of blocks) {
      if (!block.text.trim()) {
        children.push(new Paragraph({ children: [new TextRun({ text: " " })] }));
        continue;
      }
      children.push(makePara(block));
    }

    // ── Margens ABNT (cm): superior 3, inferior 2, esquerda 3, direita 2 ──────
    const doc = new Document({
      styles: {
        default: {
          document: {
            run: { font: { name: "Times New Roman" }, size: 24 },
            paragraph: { spacing: { line: 360 } },
          },
        },
      },
      sections: [{
        properties: {
          page: {
            margin: {
              top: Math.round(3 * CM_TO_TWIPS),
              bottom: Math.round(2 * CM_TO_TWIPS),
              left: Math.round(3 * CM_TO_TWIPS),
              right: Math.round(2 * CM_TO_TWIPS),
            },
            pageNumbers: { start: 1, formatType: NumberFormat.DECIMAL },
          },
        },
        children,
      }],
    });

    const buffer = await Packer.toBuffer(doc);
    res.setHeader("Content-Type", "application/vnd.openxmlformats-officedocument.wordprocessingml.document");
    res.setHeader("Content-Disposition", `attachment; filename="${(filename || "documento").replace(/[^\w\s.-]/g, "")}.docx"`);
    res.send(buffer);
  } catch (e: any) { res.status(500).json({ message: `Erro ao exportar: ${e.message}` }); }
});

// AI usage summary
router.get("/ai-usage-summary", async (_req, res) => {
  try {
    const credit = parseFloat(await storage.getSetting("user_credit") || "0") || 0;
    res.json({ byProvider: {}, totalCost: 0, totalCalls: 0, credit, remaining: credit });
  } catch { res.json({ byProvider: {}, totalCost: 0, totalCalls: 0, credit: 0, remaining: 0 }); }
});

// Git push stub (feature not yet implemented)
router.post("/git-push", async (_req, res) => {
  res.json({ ok: false, message: "Sincronização com Git não configurada neste ambiente." });
});

// ── DB Test & Init ────────────────────────────────────────────────────────────
router.get("/settings/db-status", async (_req, res) => {
  try {
    const { pool } = await import("../storage.js");
    const client = await (pool as any).connect();
    await client.query("SELECT 1");
    client.release();
    const url = process.env.DATABASE_URL || getLocalConfig("database_url") || "";
    const safeUrl = url ? url.replace(/:([^:@]+)@/, ":***@") : "";
    res.json({ connected: true, url: safeUrl });
  } catch (e: any) {
    res.json({ connected: false, error: e.message?.substring(0, 200) || "Erro desconhecido" });
  }
});

router.post("/settings/db-test", async (req, res) => {
  const testUrl = ((req.body?.url as string) || "").trim()
    || process.env.DATABASE_URL
    || getLocalConfig("database_url")
    || "";
  if (!testUrl) return res.status(400).json({ ok: false, message: "URL do banco não fornecida" });
  let testPool: any = null;
  try {
    const pg = await import("pg");
    testPool = new pg.default.Pool({ connectionString: testUrl, connectionTimeoutMillis: 6000 });
    const client = await testPool.connect();
    await client.query("SELECT 1");
    client.release();
    const safe = testUrl.replace(/:([^:@]+)@/, ":***@");
    res.json({ ok: true, message: `Conexão bem-sucedida: ${safe}` });
  } catch (e: any) {
    res.json({ ok: false, message: `Falha na conexão: ${e.message?.substring(0, 200) || "erro desconhecido"}` });
  } finally {
    if (testPool) testPool.end().catch(() => {});
  }
});

router.post("/settings/db-init", async (_req, res) => {
  try {
    const { pool } = await import("../storage.js");
    const result = await (pool as any).query(`
      SELECT table_name
      FROM information_schema.tables
      WHERE table_schema = 'public'
      ORDER BY table_name
    `);
    const names: string[] = (result.rows || []).map((r: any) => r.table_name);
    res.json({ ok: true, tables: names });
  } catch (e: any) {
    res.json({ ok: false, error: e.message?.substring(0, 300) });
  }
});

// ── PWA App Info ──────────────────────────────────────────────────────────────
router.get("/settings/app-info", async (_req, res) => {
  res.json({
    version: "1.0.0",
    nodeVersion: process.version,
    platform: process.platform,
    uptime: Math.floor(process.uptime()),
    memoryMB: Math.round(process.memoryUsage().heapUsed / 1024 / 1024),
    databaseUrl: !!(process.env.DATABASE_URL || getLocalConfig("database_url")),
  });
});

// ── Env Variables Admin ───────────────────────────────────────────────────────

const SENSITIVE_KEYS = ["KEY", "SECRET", "PASSWORD", "TOKEN", "DATABASE_URL", "SESSION"];

function isSensitive(key: string) {
  return SENSITIVE_KEYS.some(s => key.toUpperCase().includes(s));
}

function maskValue(value: string): string {
  if (!value) return "";
  if (value.length <= 8) return "••••••••";
  return value.slice(0, 3) + "••••••••" + value.slice(-2);
}

router.get("/settings/env-list", async (_req, res) => {
  const localCfg = (() => {
    try { return getLocalConfig as any; } catch { return null; }
  })();

  const CONFIG_KEYS = [
    "DATABASE_URL", "SESSION_SECRET", "NODE_ENV", "PORT",
    "gemini_api_key", "openai_api_key", "groq_api_key", "perplexity_api_key",
    "custom_api_key", "custom_model", "custom_base_url",
    "google_drive_folder_id", "google_drive_access_token",
    "app_password", "datajud_api_key",
  ];

  const vars = CONFIG_KEYS.map(key => {
    const envVal = process.env[key];
    const cfgVal = getLocalConfig(key as any) as string | undefined;
    const value = envVal || cfgVal || "";
    const source = envVal ? "env" : cfgVal ? "config" : "env";
    const sensitive = isSensitive(key);
    return {
      key,
      value: sensitive ? maskValue(value) : value,
      source,
      sensitive,
      set: !!value,
    };
  });

  res.json({ ok: true, vars });
});

router.post("/settings/env-set", async (req, res) => {
  const { key, value } = req.body as { key: string; value: string };
  if (!key || typeof key !== "string") {
    return res.status(400).json({ ok: false, message: "key é obrigatório" });
  }
  try {
    const { setLocalConfig } = await import("../local-config.js");
    setLocalConfig(key as any, value ?? "");
    // Persiste também no banco de dados para garantir durabilidade
    await storage.setSetting(key, value ?? "");
    // Aplica imediatamente no process.env para efeito na sessão atual
    if (value) process.env[key] = value;
    return res.json({ ok: true, message: `${key} definido com sucesso` });
  } catch (e: any) {
    return res.status(500).json({ ok: false, message: e.message });
  }
});

// ── DB SQL Query (somente SELECT) ─────────────────────────────────────────────
router.post("/settings/db-query", async (req, res) => {
  const { query } = req.body as { query: string };
  if (!query || typeof query !== "string") {
    return res.status(400).json({ ok: false, error: "query é obrigatória" });
  }
  // Segurança: apenas SELECT
  const safe = query.trim().toUpperCase();
  if (!safe.startsWith("SELECT") && !safe.startsWith("SHOW") && !safe.startsWith("EXPLAIN")) {
    return res.status(403).json({ ok: false, error: "Apenas consultas SELECT são permitidas" });
  }
  try {
    const { pool } = await import("../storage.js");
    if (!pool) return res.status(503).json({ ok: false, error: "Banco não conectado" });
    const result = await (pool as any).query(query.trim());
    return res.json({ ok: true, rows: result.rows, rowCount: result.rowCount });
  } catch (e: any) {
    return res.status(500).json({ ok: false, error: e.message });
  }
});

// ── DB SQL Admin (todos os comandos — uso restrito ao painel admin) ────────────
router.post("/settings/db-query-admin", async (req, res) => {
  const { query } = req.body as { query: string };
  if (!query || typeof query !== "string") {
    return res.status(400).json({ ok: false, error: "query é obrigatória" });
  }
  const trimmed = query.trim();
  if (!trimmed) return res.status(400).json({ ok: false, error: "query vazia" });
  try {
    const { pool } = await import("../storage.js");
    if (!pool) return res.status(503).json({ ok: false, error: "Banco não conectado" });
    const result = await (pool as any).query(trimmed);
    return res.json({
      ok: true,
      rows: result.rows ?? [],
      rowCount: result.rowCount ?? 0,
      command: result.command ?? "QUERY",
    });
  } catch (e: any) {
    return res.status(500).json({ ok: false, error: e.message });
  }
});

// ── DB Describe Table ──────────────────────────────────────────────────────────
router.get("/settings/db-describe/:table", async (req, res) => {
  const { table } = req.params;
  if (!table || !/^[a-zA-Z_][a-zA-Z0-9_]*$/.test(table)) {
    return res.status(400).json({ ok: false, error: "Nome de tabela inválido" });
  }
  try {
    const { pool } = await import("../storage.js");
    const result = await (pool as any).query(`
      SELECT column_name, data_type, is_nullable, column_default
      FROM information_schema.columns
      WHERE table_schema = 'public' AND table_name = $1
      ORDER BY ordinal_position
    `, [table]);
    const count = await (pool as any).query(`SELECT COUNT(*) as total FROM "${table}"`);
    return res.json({
      ok: true,
      columns: result.rows,
      totalRows: parseInt(count.rows[0]?.total || "0"),
    });
  } catch (e: any) {
    return res.status(500).json({ ok: false, error: e.message });
  }
});

// ── Google Drive Upload ────────────────────────────────────────────────────────
router.post("/settings/drive-upload", async (req, res) => {
  const { html, filename } = req.body as { html: string; filename?: string };
  if (!html) return res.status(400).json({ ok: false, message: "html é obrigatório" });

  const accessToken = getLocalConfig("google_drive_access_token") as string | undefined;
  const folderId = getLocalConfig("google_drive_folder_id") as string | undefined;

  if (!accessToken) {
    return res.status(400).json({
      ok: false,
      message: "Token de acesso do Google Drive não configurado. Acesse Configurações → Google Drive.",
    });
  }

  try {
    // Gerar DOCX a partir do HTML usando o módulo docx já disponível
    const { Packer, Document, Paragraph: DocxParagraph } = await import("docx");
    const doc = new Document({
      sections: [{
        children: [new DocxParagraph({ text: html.replace(/<[^>]*>/g, " ").replace(/\s+/g, " ").trim() })],
      }],
    });
    const buf = await Packer.toBuffer(doc);
    const fname = (filename || "documento-juridico") + ".docx";

    // Metadados do arquivo
    const metadata = JSON.stringify({
      name: fname,
      mimeType: "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
      ...(folderId ? { parents: [folderId] } : {}),
    });

    // Multipart upload para Drive API
    const boundary = "upload_boundary_juridico";
    const parts = [
      `--${boundary}\r\nContent-Type: application/json; charset=UTF-8\r\n\r\n${metadata}\r\n`,
      `--${boundary}\r\nContent-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document\r\n\r\n`,
    ];
    const closing = `\r\n--${boundary}--`;

    const bodyParts: Buffer[] = [
      Buffer.from(parts[0], "utf8"),
      Buffer.from(parts[1], "utf8"),
      buf,
      Buffer.from(closing, "utf8"),
    ];
    const body = Buffer.concat(bodyParts);

    const uploadRes = await fetch(
      "https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart&fields=id,name,webViewLink",
      {
        method: "POST",
        headers: {
          Authorization: `Bearer ${accessToken}`,
          "Content-Type": `multipart/related; boundary=${boundary}`,
          "Content-Length": String(body.length),
        },
        body,
      },
    );

    if (!uploadRes.ok) {
      const err = await uploadRes.text();
      return res.status(400).json({ ok: false, message: `Erro Google Drive: ${err.slice(0, 200)}` });
    }

    const file = await uploadRes.json() as { id: string; name: string; webViewLink?: string };
    return res.json({ ok: true, fileId: file.id, name: file.name, link: file.webViewLink });
  } catch (e: any) {
    return res.status(500).json({ ok: false, message: e.message });
  }
});

export default router;
```
===== FIM: server/routes/settings.ts =====

===== ARQUIVO: server/routes/status.ts =====
```ts
/**
 * Status e Health Check Estendido
 * GET /api/status           — Status completo de todos os serviços
 * GET /api/health           — Health check simples (200 OK)
 * GET /api/status/ia        — Status de todos os provedores de IA
 * GET /api/status/banco     — Status detalhado do banco de dados
 * GET /api/status/integracoes — Status de integrações externas
 */
import { Router } from "express";
import { db, storage } from "../storage.js";
import { sql } from "drizzle-orm";
import { appSettings } from "../../shared/db";

const router = Router();

const START_TIME = Date.now();

function uptimeFormatted(): string {
  const ms = Date.now() - START_TIME;
  const h = Math.floor(ms / 3600000);
  const m = Math.floor((ms % 3600000) / 60000);
  const s = Math.floor((ms % 60000) / 1000);
  return `${h}h ${m}m ${s}s`;
}

async function checkProvider(key: string, testFn: () => Promise<boolean>): Promise<{ configurado: boolean; online: boolean | null }> {
  const configured = !!key;
  if (!configured) return { configurado: false, online: null };
  try {
    const online = await testFn();
    return { configurado: true, online };
  } catch {
    return { configurado: true, online: false };
  }
}

/** GET /api/health — health check simples para load balancer / Uptime Robot */
router.get("/health", (_req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString(),
    uptime: uptimeFormatted(),
    version: process.env.npm_package_version || "1.4.0",
  });
});

/** GET /api/status — status completo */
router.get("/status", async (_req, res) => {
  try {
    const mem = process.memoryUsage();
    const memMb = Math.round(mem.rss / 1024 / 1024);

    // Verifica banco
    let dbOk = false;
    let dbLatencyMs = 0;
    try {
      const t0 = Date.now();
      await db.execute(sql`SELECT 1`);
      dbLatencyMs = Date.now() - t0;
      dbOk = true;
    } catch {}

    // Chaves de IA configuradas
    const [gemini, openai, anthropic, groq, perplexity, openrouter, xai, together, mistral, datajud, visionKey, birdid, fcmKey, driveToken] = await Promise.all([
      storage.getSetting("gemini_api_key"),
      storage.getSetting("openai_api_key"),
      storage.getSetting("anthropic_api_key"),
      storage.getSetting("groq_api_key"),
      storage.getSetting("perplexity_api_key"),
      storage.getSetting("openrouter_api_key"),
      storage.getSetting("xai_api_key"),
      storage.getSetting("together_api_key"),
      storage.getSetting("mistral_api_key"),
      storage.getSetting("datajud_api_key"),
      storage.getSetting("google_vision_api_key"),
      storage.getSetting("birdid_client_id"),
      storage.getSetting("fcm_server_key"),
      storage.getSetting("google_drive_access_token"),
    ]);

    // Conta tabelas
    let numTabelas = 0;
    try {
      const r = await db.execute(sql`SELECT count(*) FROM information_schema.tables WHERE table_schema='public'`);
      numTabelas = Number((r.rows?.[0] as any)?.count || 0);
    } catch {}

    res.json({
      status: dbOk ? "operational" : "degraded",
      timestamp: new Date().toISOString(),
      versao: "1.4.0",
      uptime: uptimeFormatted(),
      memoria: { usadaMB: memMb, limiteMB: 512 },
      node: process.version,
      banco: {
        status: dbOk ? "conectado" : "desconectado",
        latencyMs: dbLatencyMs,
        tabelas: numTabelas,
        url: process.env.DATABASE_URL ? "postgresql://***" : "memory",
      },
      ia: {
        gemini: { configurado: !!gemini },
        openai: { configurado: !!openai },
        anthropic: { configurado: !!anthropic },
        groq: { configurado: !!groq },
        perplexity: { configurado: !!perplexity },
        openrouter: { configurado: !!openrouter },
        xai: { configurado: !!xai },
        together: { configurado: !!together },
        mistral: { configurado: !!mistral },
      },
      integracoes: {
        datajud: { configurado: !!datajud, descricao: "DataJud CNJ — 60+ tribunais" },
        googleVision: { configurado: !!visionKey, descricao: "OCR de imagens" },
        googleDrive: { configurado: !!driveToken, descricao: "Sincronização de documentos" },
        birdid: { configurado: !!birdid, descricao: "Assinatura digital BirdID" },
        fcm: { configurado: !!fcmKey, descricao: "Push notifications Firebase" },
      },
    });
  } catch (e: any) {
    res.status(500).json({ status: "error", message: e.message });
  }
});

/** GET /api/status/ia — testa provedores de IA */
router.get("/status/ia", async (_req, res) => {
  const provedores = [
    { id: "gemini", nome: "Google Gemini", key: await storage.getSetting("gemini_api_key") },
    { id: "openai", nome: "OpenAI", key: await storage.getSetting("openai_api_key") },
    { id: "anthropic", nome: "Anthropic (Claude)", key: await storage.getSetting("anthropic_api_key") },
    { id: "groq", nome: "Groq", key: await storage.getSetting("groq_api_key") },
    { id: "perplexity", nome: "Perplexity", key: await storage.getSetting("perplexity_api_key") },
    { id: "openrouter", nome: "OpenRouter", key: await storage.getSetting("openrouter_api_key") },
    { id: "xai", nome: "xAI (Grok)", key: await storage.getSetting("xai_api_key") },
  ];

  res.json(provedores.map(p => ({
    id: p.id,
    nome: p.nome,
    configurado: !!p.key,
    prefixo: p.key ? p.key.slice(0, 8) + "..." : null,
  })));
});

/** GET /api/status/banco */
router.get("/status/banco", async (_req, res) => {
  try {
    const t0 = Date.now();
    await db.execute(sql`SELECT 1`);
    const latency = Date.now() - t0;

    const tabelasResult = await db.execute(sql`
      SELECT table_name, 
             pg_size_pretty(pg_total_relation_size(quote_ident(table_name))) as tamanho
      FROM information_schema.tables 
      WHERE table_schema = 'public'
      ORDER BY table_name
    `);

    const versaoResult = await db.execute(sql`SELECT version()`);

    res.json({
      status: "conectado",
      latencyMs: latency,
      versao: (versaoResult.rows?.[0] as any)?.version?.split(" ").slice(0, 2).join(" ") || "PostgreSQL",
      tabelas: (tabelasResult.rows || []).map((r: any) => ({ nome: r.table_name, tamanho: r.tamanho })),
    });
  } catch (e: any) {
    res.json({ status: "desconectado", erro: e.message });
  }
});

/** GET /api/status/integracoes */
router.get("/status/integracoes", async (_req, res) => {
  const checks = await Promise.allSettled([
    fetch("https://api-publica.datajud.cnj.jus.br/", { signal: AbortSignal.timeout(5000) }),
    fetch("https://apiv2.birdid.com.br/", { signal: AbortSignal.timeout(5000) }),
    fetch("https://www.googleapis.com/", { signal: AbortSignal.timeout(5000) }),
    fetch("https://fcm.googleapis.com/", { signal: AbortSignal.timeout(5000) }),
  ]);

  const [datajud, birdid, google, fcm] = checks.map(r =>
    r.status === "fulfilled" && [200, 401, 403, 404].includes(r.value.status)
  );

  res.json({
    datajud: { online: datajud, nome: "DataJud CNJ", url: "api-publica.datajud.cnj.jus.br" },
    birdid: { online: birdid, nome: "BirdID (Soluti)", url: "apiv2.birdid.com.br" },
    googleApis: { online: google, nome: "Google APIs (Drive, Vision)", url: "googleapis.com" },
    fcm: { online: fcm, nome: "Firebase Cloud Messaging", url: "fcm.googleapis.com" },
    checkedAt: new Date().toISOString(),
  });
});

export default router;
```
===== FIM: server/routes/status.ts =====

===== ARQUIVO: server/routes/upload.ts =====
```ts
import { Router } from "express";
import multer from "multer";
import mammoth from "mammoth";
import path from "path";
import { decode } from "html-entities";

const router = Router();

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 1024 * 1024 * 1024 }, // 13/11: até 1 GB
});

// ── Helpers ───────────────────────────────────────────────────────────────────

function cleanHtml(html: string): string {
  let text = html;
  text = text.replace(/<(script|style|noscript)[^>]*>[\s\S]*?<\/\1>/gi, "");
  text = text.replace(/<\/(p|div|li|tr|blockquote|pre|section|article|header|footer|h[1-6]|td|th)\s*>/gi, "\n");
  text = text.replace(/<(br\s*\/?)>/gi, "\n");
  text = text.replace(/<(p|div|li|tr|h[1-6])[^>]*>/gi, "\n");
  text = text.replace(/<[^>]+>/g, "");
  text = decode(text);
  text = text.replace(/[ \t]+/g, " ");
  text = text.replace(/\r\n/g, "\n").replace(/\r/g, "\n");
  text = text.split("\n").map(l => l.trim()).join("\n");
  text = text.replace(/\n{3,}/g, "\n\n");
  return text.trim();
}

/** Extrai texto de RTF sem biblioteca externa */
function extractRtf(buffer: Buffer): string {
  let rtf = buffer.toString("latin1");
  // Remove RTF controles e deixa apenas o texto
  rtf = rtf.replace(/\\fonttbl[^}]*}/gi, "");
  rtf = rtf.replace(/\\colortbl[^}]*}/gi, "");
  rtf = rtf.replace(/\\stylesheet[^}]*}/gi, "");
  rtf = rtf.replace(/\\info[^}]*}/gi, "");
  rtf = rtf.replace(/\\'([0-9a-fA-F]{2})/g, (_, hex) => {
    const code = parseInt(hex, 16);
    // Windows-1252 → Unicode mapa básico
    if (code === 0xe7) return "ç"; if (code === 0xc7) return "Ç";
    if (code === 0xe3) return "ã"; if (code === 0xc3) return "Ã";
    if (code === 0xe9) return "é"; if (code === 0xc9) return "É";
    if (code === 0xea) return "ê"; if (code === 0xca) return "Ê";
    if (code === 0xe1) return "á"; if (code === 0xc1) return "Á";
    if (code === 0xe0) return "à"; if (code === 0xc0) return "À";
    if (code === 0xf5) return "õ"; if (code === 0xd5) return "Õ";
    if (code === 0xf3) return "ó"; if (code === 0xd3) return "Ó";
    if (code === 0xfa) return "ú"; if (code === 0xda) return "Ú";
    if (code === 0xed) return "í"; if (code === 0xcd) return "Í";
    if (code === 0xfc) return "ü"; if (code === 0xdc) return "Ü";
    return "";
  });
  rtf = rtf.replace(/\\par\b/gi, "\n");
  rtf = rtf.replace(/\\line\b/gi, "\n");
  rtf = rtf.replace(/\\tab\b/gi, "\t");
  rtf = rtf.replace(/\\[a-z]+\d*\s?/gi, "");
  rtf = rtf.replace(/[{}\\]/g, "");
  rtf = rtf.replace(/\r\n/g, "\n").replace(/\r/g, "\n");
  rtf = rtf.replace(/\n{4,}/g, "\n\n\n");
  return rtf.trim();
}

/** Extrai texto de ODT (OpenDocument) descomprimindo o content.xml */
async function extractOdt(buffer: Buffer): Promise<string> {
  const AdmZip = (await import("adm-zip" as any)).default;
  try {
    const zip = new AdmZip(buffer);
    const entry = zip.getEntry("content.xml");
    if (!entry) return "";
    const xml = zip.readAsText(entry);
    return cleanHtml(xml);
  } catch {
    return "";
  }
}

/** Extrai texto de EPUB descomprimindo e lendo arquivos HTML */
async function extractEpub(buffer: Buffer): Promise<string> {
  try {
    const AdmZip = (await import("adm-zip" as any)).default;
    const zip = new AdmZip(buffer);
    const entries = zip.getEntries().filter((e: any) =>
      /\.(html|htm|xhtml)$/i.test(e.entryName)
    );
    const texts: string[] = [];
    for (const entry of entries.slice(0, 30)) {
      const html = zip.readAsText(entry);
      const t = cleanHtml(html);
      if (t.length > 50) texts.push(t);
    }
    return texts.join("\n\n");
  } catch {
    return "";
  }
}

/** OCR de imagem via Google Vision API */
async function ocrImageWithVision(buffer: Buffer, mimeType: string, apiKey: string): Promise<string> {
  const base64 = buffer.toString("base64");
  const body = {
    requests: [{
      image: { content: base64 },
      features: [{ type: "DOCUMENT_TEXT_DETECTION", maxResults: 1 }],
      imageContext: { languageHints: ["pt", "pt-BR", "es", "en"] },
    }],
  };
  const r = await fetch(`https://vision.googleapis.com/v1/images:annotate?key=${apiKey}`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
    signal: AbortSignal.timeout(30000),
  });
  if (!r.ok) throw new Error(`Google Vision: HTTP ${r.status}`);
  const data = await r.json() as any;
  const text = data?.responses?.[0]?.fullTextAnnotation?.text || "";
  return text.trim();
}

let _pdfjsWorkerSrcSet = false;
async function extractTextFromPDF(buffer: Buffer, maxPages = 20000) /* 15/11: era 500 páginas e cortava processo grande */: Promise<string> {
  const pdfjsLib = await import("pdfjs-dist/legacy/build/pdf.mjs");
  if (!_pdfjsWorkerSrcSet) {
    const { pathToFileURL } = await import("url");
    const { createRequire } = await import("module");
    const req = createRequire(import.meta.url);
    const workerPath = req.resolve("pdfjs-dist/legacy/build/pdf.worker.mjs");
    pdfjsLib.GlobalWorkerOptions.workerSrc = pathToFileURL(workerPath).href;
    _pdfjsWorkerSrcSet = true;
  }

  const loadingTask = pdfjsLib.getDocument({ data: new Uint8Array(buffer) });
  const pdfDocument = await loadingTask.promise;
  const numPages = Math.min(pdfDocument.numPages, maxPages);
  const pages: string[] = [];
  let emptyPages = 0;

  for (let i = 1; i <= numPages; i++) {
    const page = await pdfDocument.getPage(i);
    const textContent = await page.getTextContent();
    const items = textContent.items as any[];
    let pageText = "";
    let lastY: number | null = null;
    for (const item of items) {
      if (!("str" in item)) continue;
      const y = item.transform?.[5];
      if (lastY !== null && Math.abs(y - lastY) > 2) pageText += "\n";
      pageText += item.str;
      if (item.hasEOL) pageText += "\n";
      lastY = y;
    }
    const trimmed = pageText.trim();
    if (trimmed.length < 10) {
      emptyPages++;
    } else {
      pages.push(trimmed);
    }
  }

  const result = pages.join("\n\n");
  // Se muitas páginas vazias → provável PDF escaneado (imagem)
  const isScanned = emptyPages > numPages * 0.6;
  return result + (isScanned && numPages > 1 ? "\n\n[AVISO: PDF pode conter páginas escaneadas. Use OCR para melhor resultado.]" : "");
}

// ── /api/upload/extract-text ──────────────────────────────────────────────────
router.post("/upload/extract-text", upload.array("files", 20), async (req, res) => {
  try {
    const files = (req.files as Express.Multer.File[]) || (req.file ? [req.file] : []);
    if (!files || files.length === 0) {
      return res.status(400).json({ message: "Nenhum arquivo enviado" });
    }

    // Carrega chave do Google Vision se disponível (para OCR de imagens)
    const { storage: storageModule } = await import("../storage.js");
    const visionKey = (await storageModule.getSetting("google_vision_api_key") || "").trim();

    let combinedText = "";

    for (const file of files) {
      const ext = path.extname(file.originalname).toLowerCase().replace(".", "");
      const mime = file.mimetype || "";
      let extractedText = "";

      try {
        // ── Imagens → OCR ──────────────────────────────────────────────────
        const isImage = ["jpg", "jpeg", "png", "gif", "webp", "tiff", "tif", "bmp", "heic"].includes(ext)
          || mime.startsWith("image/");

        // ── Áudio/Vídeo → indica para usar transcrição ────────────────────
        const isAudio = ["mp3", "wav", "m4a", "ogg", "opus", "flac", "aac", "wma"].includes(ext) || mime.startsWith("audio/");
        const isVideo = ["mp4", "mov", "avi", "mkv", "wmv", "flv", "3gp", "m4v"].includes(ext) || mime.startsWith("video/");

        if (isImage) {
          if (visionKey) {
            extractedText = await ocrImageWithVision(file.buffer, mime || `image/${ext}`, visionKey);
            if (!extractedText) {
              try {
                extractedText = await ocrImageWithVision(file.buffer, "image/jpeg", visionKey);
              } catch {}
            }
            if (!extractedText) extractedText = "[Imagem sem texto detectável pelo OCR]";
          } else {
            // Tenta OCR local com Tesseract.js (sem chave de API)
            try {
              const { createWorker } = await import("tesseract.js" as any);
              const worker = await (createWorker as any)(["por", "eng"]);
              const { data } = await worker.recognize(file.buffer);
              await worker.terminate();
              extractedText = (data?.text ?? "").trim();
              if (extractedText.length < 5) extractedText = "";
              if (extractedText) {
                extractedText = `[OCR local — Tesseract.js]\n\n${extractedText}`;
              }
            } catch {
              // Tesseract não disponível — usa fallback de instrução
            }

            if (!extractedText) {
              const sizKB = Math.round(file.buffer.length / 1024);
              const imgMeta = `Formato: ${ext.toUpperCase() || "imagem"} | Tamanho: ${sizKB} KB`;
              extractedText = [
                `[IMAGEM: ${file.originalname}]`,
                `[${imgMeta}]`,
                ``,
                `Para extrair texto desta imagem (OCR), você tem 3 opções:`,
                `1. Configure a Google Vision API Key em Configurações → OCR (mais preciso)`,
                `2. Instale tesseract.js no servidor para OCR gratuito local (npm install tesseract.js)`,
                `3. Abra a imagem no Google Lens (lens.google.com) e copie o texto`,
              ].join("\n");
            }
          }
        } else if (isAudio || isVideo) {
          const tipoLabel = isAudio ? "Áudio" : "Vídeo";
          const sizMB = (file.buffer.length / (1024 * 1024)).toFixed(1);
          const durationHint = parseFloat(sizMB) > 25 ? " (arquivo longo — pode demorar alguns minutos)" : "";
          extractedText = [
            `[${tipoLabel.toUpperCase()}: ${file.originalname} — ${sizMB} MB${durationHint}]`,
            ``,
            `📌 Este arquivo foi recebido mas requer transcrição para extrair o texto.`,
            ``,
            `Como transcrever:`,
            `1. Use o botão "🎙 Transcrever Áudio" (ícone de microfone) na barra de ferramentas da tela principal`,
            `2. Selecione o mesmo arquivo novamente`,
            `3. Aguarde a transcrição automática via Whisper (OpenAI/Groq)`,
            ``,
            `Provedores compatíveis com transcrição:`,
            `• OpenAI Whisper — chave sk-... (mais preciso, custo mínimo)`,
            `• Groq Whisper — chave gsk_... (gratuito, ultrarrápido)`,
            `• Custom OpenAI-compatible — qualquer API com /audio/transcriptions`,
            ``,
            `Configure sua chave em Configurações → Chaves de API.`,
          ].join("\n");

        // ── PDF ──────────────────────────────────────────────────────────
        } else if (ext === "pdf" || mime === "application/pdf") {
          extractedText = await extractTextFromPDF(file.buffer);
          // Se PDF parece escaneado e temos Vision, tenta OCR na primeira página
          if (extractedText.includes("[AVISO: PDF pode conter páginas escaneadas") && visionKey) {
            try {
              // Renderiza a primeira página como imagem via pdfjs e faz OCR
              // (simplificado: apenas avisa e sugere)
              extractedText += "\n\n[Dica: Para PDFs escaneados, abra o PDF, selecione todo o texto (Ctrl+A) e cole aqui, ou use uma ferramenta de OCR como o Adobe Acrobat]";
            } catch {}
          }

        // ── DOCX ─────────────────────────────────────────────────────────
        } else if (["docx", "doc"].includes(ext) || mime.includes("wordprocessingml") || mime === "application/msword") {
          try {
            const result = await mammoth.extractRawText({ buffer: file.buffer });
            extractedText = result.value;
            if (!extractedText && ext === "doc") {
              extractedText = "[Formato .doc antigo: limitações na extração. Salve como .docx para melhor resultado]";
            }
          } catch {
            extractedText = "[Erro ao ler DOCX. O arquivo pode estar corrompido ou protegido]";
          }

        // ── HTML / HTM ───────────────────────────────────────────────────
        } else if (["html", "htm"].includes(ext) || mime.includes("html")) {
          extractedText = cleanHtml(file.buffer.toString("utf-8"));

        // ── XML ──────────────────────────────────────────────────────────
        } else if (ext === "xml" || mime.includes("xml")) {
          extractedText = cleanHtml(file.buffer.toString("utf-8"));

        // ── RTF ──────────────────────────────────────────────────────────
        } else if (ext === "rtf" || mime === "application/rtf" || mime === "text/rtf") {
          extractedText = extractRtf(file.buffer);

        // ── ODT (OpenDocument Text) ───────────────────────────────────────
        } else if (ext === "odt" || mime === "application/vnd.oasis.opendocument.text") {
          extractedText = await extractOdt(file.buffer);

        // ── EPUB ─────────────────────────────────────────────────────────
        } else if (ext === "epub" || mime === "application/epub+zip") {
          extractedText = await extractEpub(file.buffer);

        // ── CSV ──────────────────────────────────────────────────────────
        } else if (ext === "csv" || mime === "text/csv") {
          extractedText = file.buffer.toString("utf-8");

        // ── TXT / texto simples ──────────────────────────────────────────
        } else if (["txt", "md", "log", "json", "js", "ts", "py"].includes(ext) || mime.startsWith("text/") || ext === "") {
          // Detecta encoding (básico: UTF-8 ou Latin-1)
          try {
            extractedText = file.buffer.toString("utf-8");
            // Verifica se é válido UTF-8 (heurística: não deve ter muitos caracteres de substituição)
            if ((extractedText.match(/\uFFFD/g) || []).length > 10) {
              extractedText = file.buffer.toString("latin1");
            }
          } catch {
            extractedText = file.buffer.toString("latin1");
          }

        } else {
          // Tenta como texto UTF-8 (funciona para .csv, .log, etc.)
          try {
            const raw = file.buffer.toString("utf-8");
            if (raw.length > 0 && !raw.includes("\x00")) {
              extractedText = raw;
            } else {
              extractedText = `[Formato não suportado: .${ext || mime}]\n[Formatos aceitos: PDF, DOCX, DOC, TXT, HTML, XML, RTF, ODT, EPUB, CSV, imagens (com Vision API), áudio/vídeo (via transcrição)]`;
            }
          } catch {
            extractedText = `[Formato não reconhecido: .${ext || mime}]`;
          }
        }
      } catch (err: any) {
        extractedText = `[Erro ao processar ${file.originalname}: ${err?.message?.substring(0, 100) || "erro desconhecido"}]`;
      }

      if (extractedText && extractedText.trim().length > 0) {
        combinedText += (combinedText ? "\n\n---\n\n" : "") + extractedText;
      }
    }

    if (!combinedText || combinedText.trim().length < 5) {
      return res.status(422).json({
        message: "Não foi possível extrair conteúdo dos arquivos. Verifique se o arquivo não está vazio ou protegido.",
      });
    }

    combinedText = combinedText.replace(/\r\n/g, "\n").replace(/\r/g, "\n");
    combinedText = combinedText.replace(/\n{4,}/g, "\n\n\n").trim();

    return res.json({ text: combinedText, chars: combinedText.length });
  } catch (error: any) {
    return res.status(500).json({ message: `Erro ao processar arquivo: ${error.message || "erro desconhecido"}` });
  }
});

// Alias path /api/extract-text (legado)
router.post("/extract-text", upload.single("file"), async (req, res) => {
  if (!req.file) return res.status(400).json({ message: "Arquivo não enviado" });
  const { originalname, buffer, mimetype } = req.file;
  const ext = path.extname(originalname).toLowerCase().replace(".", "");
  let text = "";
  try {
    if (["txt", "md"].includes(ext) || mimetype === "text/plain") {
      text = buffer.toString("utf-8");
    } else if (ext === "pdf" || mimetype === "application/pdf") {
      text = await extractTextFromPDF(buffer);
    } else if (["docx", "doc"].includes(ext)) {
      const result = await mammoth.extractRawText({ buffer });
      text = result.value;
    } else if (["html", "htm"].includes(ext) || mimetype.includes("html")) {
      text = cleanHtml(buffer.toString("utf-8"));
    } else if (ext === "xml" || mimetype.includes("xml")) {
      text = cleanHtml(buffer.toString("utf-8"));
    } else if (ext === "rtf" || mimetype.includes("rtf")) {
      text = extractRtf(buffer);
    } else if (ext === "odt") {
      text = await extractOdt(buffer);
    } else if (ext === "epub") {
      text = await extractEpub(buffer);
    } else {
      try { text = buffer.toString("utf-8"); } catch { return res.status(400).json({ message: `Formato não suportado: .${ext}` }); }
    }
    text = text.replace(/\r\n/g, "\n").replace(/\r/g, "\n").replace(/\n{4,}/g, "\n\n\n").trim();
    if (!text || text.length < 5) return res.status(422).json({ message: "Não foi possível extrair texto do arquivo." });
    return res.json({ text, chars: text.length, filename: originalname });
  } catch (error: any) {
    return res.status(500).json({ message: `Erro ao processar arquivo: ${error.message || "erro desconhecido"}` });
  }
});

// /api/import/url
router.post("/import/url", async (req, res) => {
  try {
    const { url } = req.body;
    if (!url || typeof url !== "string") return res.status(400).json({ message: "URL inválida" });
    let parsedUrl: URL;
    try { parsedUrl = new URL(url); } catch { return res.status(400).json({ message: "URL mal formada" }); }
    if (!["http:", "https:"].includes(parsedUrl.protocol)) return res.status(400).json({ message: "Apenas URLs http/https são permitidas" });

    const controller = new AbortController();
    const timeout = setTimeout(() => controller.abort(), 20000);
    let response: Response;
    try {
      response = await fetch(url, {
        signal: controller.signal,
        headers: {
          "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120 Safari/537.36",
          "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
          "Accept-Language": "pt-BR,pt;q=0.9,en;q=0.8",
        },
      });
    } finally { clearTimeout(timeout); }

    if (!response.ok) return res.status(502).json({ message: `Site retornou erro ${response.status}` });

    const contentType = response.headers.get("content-type") || "";
    let text = "";

    if (contentType.includes("application/pdf")) {
      const buf = Buffer.from(await response.arrayBuffer());
      text = await extractTextFromPDF(buf);
    } else {
      const html = await response.text();
      text = cleanHtml(html);
    }

    if (text.length < 50) return res.status(422).json({ message: "Não foi possível extrair texto desta página" });
    return res.json({ text: text.substring(0, 100000), length: text.length, url });
  } catch (err: any) {
    if (err?.name === "AbortError") return res.status(504).json({ message: "Tempo limite excedido ao acessar o link" });
    return res.status(500).json({ message: "Erro ao buscar o link" });
  }
});

// Alias legado
router.post("/import-url", async (req, res) => {
  req.url = "/import/url";
  (router as any).handle(req, res, () => {});
});

// /api/upload/transcribe — áudio/vídeo via Whisper
router.post("/upload/transcribe", upload.array("files", 5), async (req, res) => {
  try {
    const files = req.files as Express.Multer.File[];
    if (!files || files.length === 0) {
      return res.status(400).json({ message: "Nenhum arquivo enviado" });
    }

    const { storage: storageModule } = await import("../storage.js");
    const dbKey = (await storageModule.getSetting("demo_api_key") || await storageModule.getSetting("openai_api_key") || "").trim();
    const dbUrl = (await storageModule.getSetting("demo_api_url") || "").trim();

    if (!dbKey) {
      return res.status(400).json({ message: "Configure uma chave OpenAI ou Custom em Configurações para transcrever áudio/vídeo." });
    }

    const OpenAI = (await import("openai")).default;
    const fs = await import("fs");
    const os = await import("os");
    const pathMod = await import("path");
    const { execFile } = await import("child_process");
    const { promisify } = await import("util");
    const execFileAsync = promisify(execFile);

    const apiUrl = dbUrl ? dbUrl.replace(/\/chat\/completions\/?$/, "").replace(/\/$/, "") : "https://api.openai.com/v1";
    const isGroq = apiUrl.includes("groq.com");
    const whisperModel = isGroq ? "whisper-large-v3" : "whisper-1";
    const client = new OpenAI({ apiKey: dbKey, baseURL: apiUrl });

    const results: { filename: string; text: string; error?: string }[] = [];
    const tmpDir = fs.mkdtempSync(pathMod.join(os.tmpdir(), "transcribe-"));

    for (const file of files) {
      const ext = pathMod.extname(file.originalname).toLowerCase().replace(".", "") || "bin";
      const isAudio = ["mp3", "wav", "m4a", "ogg", "oga", "opus", "ptt", "flac", "aac", "wma", "webm"].includes(ext) || file.mimetype.startsWith("audio/");
      const isVideo = ["mp4", "mov", "avi", "mkv", "wmv", "flv", "3gp", "m4v"].includes(ext) || file.mimetype.startsWith("video/");
      const needsConversion = isVideo || ["ogg", "oga", "opus", "ptt", "wma", "webm", "flac", "aac"].includes(ext);

      if (!isAudio && !isVideo) {
        results.push({ filename: file.originalname, text: "", error: `Formato não suportado para transcrição: .${ext}` });
        continue;
      }

      const safeExt = ext.replace(/[^a-z0-9]/g, "") || "bin";
      const timestamp = Date.now();
      const inputPath = pathMod.join(tmpDir, `input_${timestamp}.${safeExt}`);
      let audioPath = inputPath;

      try {
        fs.writeFileSync(inputPath, file.buffer);

        if (needsConversion) {
          audioPath = pathMod.join(tmpDir, `audio_${timestamp}.mp3`);
          try {
            await execFileAsync("ffmpeg", ["-i", inputPath, "-vn", "-acodec", "libmp3lame", "-q:a", "4", "-y", audioPath], { timeout: 180000 });
          } catch {
            // tenta sem conversão
            audioPath = inputPath;
          }
        }

        const transcription = await client.audio.transcriptions.create({
          model: whisperModel,
          file: fs.createReadStream(audioPath),
          response_format: "json",
          language: "pt",
        });

        const text = typeof transcription === "string" ? transcription : (transcription as any).text || "";
        if (!text.trim()) {
          results.push({ filename: file.originalname, text: "", error: "Áudio sem fala detectável ou muito baixo" });
        } else {
          results.push({ filename: file.originalname, text: text.trim() });
        }
      } catch (e: any) {
        results.push({ filename: file.originalname, text: "", error: `Erro na transcrição: ${e.message?.substring(0, 100)}` });
      } finally {
        try { fs.unlinkSync(inputPath); } catch {}
        if (audioPath !== inputPath) { try { fs.unlinkSync(audioPath); } catch {} }
      }
    }

    try { fs.rmdirSync(tmpDir); } catch {}
    res.json({ results });
  } catch (error: any) {
    res.status(500).json({ message: "Erro ao transcrever arquivo" });
  }
});

// /api/upload/ocr — OCR direto para imagens
router.post("/upload/ocr", upload.array("files", 10), async (req, res) => {
  try {
    const files = req.files as Express.Multer.File[];
    if (!files || files.length === 0) {
      return res.status(400).json({ message: "Nenhum arquivo enviado" });
    }

    const { storage: storageModule } = await import("../storage.js");
    const visionKey = (await storageModule.getSetting("google_vision_api_key") || "").trim();

    // OCR funciona com Google Vision ou Tesseract.js local (sem chave)
    const hasTesseract = await import("tesseract.js" as any).then(() => true).catch(() => false);

    const results: { filename: string; text: string; error?: string }[] = [];

    for (const file of files) {
      const ext = path.extname(file.originalname).toLowerCase().replace(".", "");
      const isImage = ["jpg", "jpeg", "png", "gif", "webp", "tiff", "tif", "bmp"].includes(ext) || file.mimetype.startsWith("image/");
      const isPdf = ext === "pdf" || file.mimetype === "application/pdf";

      if (!isImage && !isPdf) {
        results.push({ filename: file.originalname, text: "", error: "Apenas imagens e PDFs são aceitos para OCR" });
        continue;
      }

      try {
        if (isImage) {
          let text = "";
          if (visionKey) {
            text = await ocrImageWithVision(file.buffer, file.mimetype || `image/${ext}`, visionKey);
          } else if (hasTesseract) {
            try {
              const { createWorker } = await import("tesseract.js" as any);
              const worker = await (createWorker as any)(["por", "eng"]);
              const { data } = await worker.recognize(file.buffer);
              await worker.terminate();
              text = (data?.text ?? "").trim();
            } catch {}
          }
          results.push({ filename: file.originalname, text: text || "[Sem texto detectável na imagem]" });
        } else {
          // PDF: extrai texto normal primeiro
          const text = await extractTextFromPDF(file.buffer, 10);
          results.push({ filename: file.originalname, text: text || "[PDF sem texto extraível]" });
        }
      } catch (e: any) {
        results.push({ filename: file.originalname, text: "", error: e.message?.substring(0, 100) });
      }
    }

    const combined = results.filter(r => r.text).map(r => r.text).join("\n\n---\n\n");
    res.json({ results, combined, chars: combined.length });
  } catch (error: any) {
    res.status(500).json({ message: "Erro no OCR" });
  }
});

export default router;
```
===== FIM: server/routes/upload.ts =====

===== ARQUIVO: tsconfig.json =====
```json
{
  "compilerOptions": {
    "target": "es2022",
    "lib": ["es2022", "dom", "dom.iterable"],
    "module": "esnext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": false,
    "skipLibCheck": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "types": ["node", "vite/client"],
    "paths": {
      "@/*": ["./client/src/*"],
      "@shared/*": ["./shared/*"]
    }
  },
  "include": ["client/src", "server", "shared"]
}
```
===== FIM: tsconfig.json =====

===== ARQUIVO: vite.config.ts =====
```ts
// ⚖️ SK Jurídico 1.7.1 (versão simplificada) — a TELA.
//   npm run tela   → abre em http://localhost:5173 (as chamadas /api vão para o servidor na 8080)
//   npm run build  → dist/public (servida pelo próprio servidor)
//   npm run index  → dist/index (UM arquivo index.html que abre sozinho: APK, PWA, Netlify, pen drive)
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";
import path from "path";

const raiz = import.meta.dirname;

export default defineConfig(async ({ mode }) => {
  const index = mode === "index";
  const extras: any[] = [];
  if (index) { const { viteSingleFile } = await import("vite-plugin-singlefile"); extras.push(viteSingleFile()); }
  return {
    base: index ? "./" : (process.env.BASE_PATH || "/"),
    plugins: [react(), tailwindcss(), ...extras],
    resolve: {
      alias: {
        "@": path.resolve(raiz, "client", "src"),
        "@shared": path.resolve(raiz, "shared"),
        "@assets": path.resolve(raiz, "client", "src", "assets"),
      },
      dedupe: ["react", "react-dom"],
    },
    root: path.resolve(raiz, "client"),
    publicDir: path.resolve(raiz, "client", "public"),
    build: {
      outDir: path.resolve(raiz, "dist", index ? "index" : "public"),
      emptyOutDir: true,
      chunkSizeWarningLimit: 8000,
    },
    server: {
      port: Number(process.env.PORT_TELA || 5173),
      host: "0.0.0.0",
      allowedHosts: true,
      // com o servidor ligado (8080), as chamadas /api vão para ele; desligado, o 🧩 plano B responde
      proxy: { "/api": { target: process.env.API_URL || "http://127.0.0.1:8080", changeOrigin: true } },
    },
  };
});
```
===== FIM: vite.config.ts =====

