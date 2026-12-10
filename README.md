# Segurometro — versão GitHub (sem servidor)

Tudo roda no navegador. Os dados ficam salvos no aparelho (mesmo offline) e, se você conectar o GitHub,
são gravados direto pela API do GitHub na pasta **segurometro** de um repositório seu. Não há servidor
nem IA: a leitura de fichas por foto/PDF é feita no próprio aparelho, por marcações.

## 1. Publicar o app (GitHub Pages)
1. Crie uma conta no GitHub e um repositório **público** chamado `segurometro` (só o app; não contém dados).
2. Em *Add file → Upload files*, envie o conteúdo desta pasta (`index.html`, `sw.js`,
   `manifest.webmanifest`, `icon-192.png`, `icon-512.png`) na raiz do repositório.
3. *Settings → Pages → Build and deployment → Deploy from a branch → main / (root)*.
4. Em alguns minutos o app abre em `https://SEU-USUARIO.github.io/segurometro/`.
   No celular: abra o endereço e use "Adicionar à tela inicial". Abra uma vez com internet para o app
   guardar os arquivos; depois disso ele abre offline.
   (Em conta gratuita o GitHub Pages costuma exigir repositório público; confira a regra atual do GitHub.)

## 2. Repositório dos dados (PRIVADO)
1. Crie outro repositório, **privado**, por exemplo `segurometro-dados`. Nunca guarde dados no repositório público.
2. Crie um token: GitHub → *Settings → Developer settings → Personal access tokens → Fine-grained tokens*.
   Acesso somente a `segurometro-dados`, permissão **Contents: Read and write**, com data de validade.
3. No app: menu **Armazenamento → GitHub**. Informe usuário, repositório (`segurometro-dados`), branch (`main`),
   pasta (`segurometro`) e o token → *Conectar e sincronizar*.

O app passa a manter, dentro de `segurometro/` do repositório privado:
- `rec-AAAA-MM.json` — um arquivo por mês com os registros;
- `cfg.json` e `del.json` — configuração e exclusões;
- `backup.json` — cópia completa, sempre reescrita quando algo muda.

Cada aparelho conectado lê e atualiza os mesmos arquivos (em conflito vence o registro mais recente;
a gravação simultânea é refeita automaticamente). Sem internet, o app guarda no aparelho e envia depois.
O histórico de versões do próprio GitHub guarda cada alteração.

Restaurar: baixe o `backup.json` do GitHub e use *Configurações → Restaurar backup*.
Opcional: em *Armazenamento → Pasta do computador* (Chrome/Edge) o app também grava os arquivos numa pasta local.

## 3. Metas por setor
Padrão: AMB, CGO, UICC, UICM, UIO, PED, P.S, UCI e UTI → metas 1, 2, 3 e 6; CC e CPN → meta 4.
Só essas metas aparecem no dashboard, na exportação e entram na adesão média do setor. Ajuste em
*Configurações → Metas aplicáveis por setor*. A adesão de cada meta é informada à mão ou importada por planilha
(*Integração*).

## 4. Fichas impressas (foto ou PDF digitalizado)
1. *Ficha por foto → Baixar ficha do setor* e imprima em A4.
2. Marque **um quadrado por item com X**, com caneta escura. Não escreva dados de pacientes.
3. Fotografe a folha inteira (sem sombra forte, com os 4 quadrados pretos dos cantos visíveis) ou digitalize em PDF.
   Pode enviar várias páginas de uma vez.
4. O app lê o setor e a versão pelo código impresso no topo, lê as marcações e abre a ronda para **conferência**.
   Marcação dupla, fraca ou ausente gera alerta; a data e o avaliador são digitados por você. O quadro de
   anotações aparece como imagem para você transcrever.
5. Se os itens da ronda forem alterados depois da impressão, o app recusa a ficha antiga: imprima uma nova.

## Limites e cuidados
- O token fica guardado no navegador do aparelho. Use só em aparelhos seus e revogue-o se um aparelho for perdido.
- Sem servidor não existe controle real de perfis: quem tem o token e acesso ao app pode alterar dados.
- Registros não devem conter dados identificáveis de pacientes (LGPD).
- Para atualizar o app, substitua o `index.html` no repositório e abra o app duas vezes.
- Testado com simulações (sincronização com a API do GitHub simulada, conflitos, offline, exclusões, metas por
  setor, exportações e leitura de fichas sintéticas com rotação, perspectiva e sombra). **Faça um teste real**
  com o GitHub, com uma ficha impressa de verdade e com seus celulares antes de usar oficialmente.
