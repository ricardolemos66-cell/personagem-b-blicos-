# Personagens Bíblicos — Ricardo Lemos

Aplicativo web estático em HTML, CSS e JavaScript, adaptável a celular e computador.

## Arquivos desta pasta
- `index.html`: aplicativo principal.
- `assets/capa-jesus-cruz.png`: imagem da capa e tela de entrada.
- `assets/icon-192.png` e `assets/icon-512.png`: ícones para instalação como aplicativo.
- `manifest.webmanifest`: nome, ícones e configurações do app instalável.
- `sw.js`: cache para uso offline depois do primeiro acesso.
- `icon.svg`: ícone vetorial alternativo.

## Publicar no GitHub Pages
1. Baixe e extraia o ZIP no computador.
2. Abra a pasta extraída. Entre nela e selecione os itens que estão dentro dela — não envie somente o arquivo ZIP.
3. No GitHub, crie um repositório público (ou use um existente).
4. Envie `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` e a pasta `assets` para a raiz do repositório. Mantenha a pasta `assets` e seus arquivos juntos.
5. No repositório, abra **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/(root)`, depois salve.
6. Aguarde o GitHub publicar e abra o endereço `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
7. No Android, abra esse endereço no Chrome, toque no menu ⋮ e escolha **Instalar app** ou **Adicionar à tela inicial**, conforme a opção exibida. No computador, use o ícone de instalação do navegador, se aparecer.

## Sobre Bitnami
Para este projeto não é necessário Bitnami, servidor PHP, banco de dados ou instalação de servidor. O GitHub Pages hospeda os arquivos estáticos diretamente. Se você quis dizer outro serviço de hospedagem, os mesmos arquivos podem ser enviados à pasta pública desse serviço.

## Login
Senha de demonstração configurada: `123Lemos`. É somente uma barreira visual no navegador, não é segurança real; a senha pode ser encontrada no código HTML. Não coloque informações confidenciais no aplicativo.

## Sermões e cópias de segurança
Os sermões são guardados no armazenamento local do navegador/aparelho. Use **Meus Sermões → Exportar meus sermões** para baixar um backup JSON. Em outro aparelho ou navegador, use **Importar backup**. O GitHub Pages não sincroniza automaticamente os dados entre dispositivos.

## Atualização do site
Quando substituir os arquivos no GitHub, mantenha os nomes e a estrutura de pastas. O cache do aplicativo é atualizado pela versão `personagens-biblicos-rl-v3` em `sw.js`. Se o aparelho continuar mostrando uma versão antiga, feche o app e reabra o site com internet; se necessário, limpe os dados/cache do site no navegador.

## Estado do conteúdo
O índice de nomes e as fichas biográficas são uma base inicial em desenvolvimento. Revise os estudos e as referências bíblicas antes de usar em sermões ou distribuir como material de ensino.
