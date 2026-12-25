# Changelog — Mobile TK

Histórico das versões publicadas em [Releases](../../releases)
(APKs em `MobileTK-<versão>.apk`). Todas as versões usam a mesma assinatura:
atualizar por cima preserva os dados do app.

## 1.2 (build 1200) - 25/12/2026

### Interface (pacote visual 1.2)

- Diálogos viram bottom sheets (grip, cantos superiores, teto de 78% da tela).
- Abas em chip (pill) com borda accent na aba ativa; fio accent sob o cabeçalho.
- Bolha COPIAR na barra auxiliar (copia a tela visível ou o histórico rolado;
  toast `copiado: N linhas`).
- Cabeçalho com título `MOBILE TOOLKIT v1.2`, engrenagem de ajustes, WARP,
  status, LOJA e SAIR; alvos de toque de 48 dp.
- Barra auxiliar: `+ NOVA`, `SESS`, `STOP` e `PROMPT` fixas + bolha MAIS
  (COPIAR, ANEXAR, MODO, MODELO, ADDONS, AJUSTES).

### Correções (rodadas 2-8, mesma versão 1200)

- Contraste AA nos 6 temas e contraste não textual 3:1; piso tipográfico
  12/13 sp; acentos e textos revisados.
- Fechar aba rodando pede confirmação; um só `+` (abre o menu de `+ NOVA`);
  `+ NOVA` arredondada.
- Painel SESSÕES com `TENTAR DE NOVO` (retry), filtro de 48 dp e opções da
  sessão por toque longo.
- Menu do `V` (permissão) com `UMA VEZ` / `SEMPRE`; barra de teclas reordenada
  (`ESC TAB CTRL ALT HOME END PGUP PGDN PASTE`) com fade lateral.
- Status e WARP com descrição acessível e anúncio em mudança.
- LOJA corrigida: 372 ferramentas e 187 ícones (nomes de assets com `\`
  normalizados no build).
- SESSÕES: troca de sessão e STOP pelo plugin nativo `mtk-control` (fallback
  por macro).
- Sessão de IA preservada ao voltar do segundo plano; teclado com
  composição/acentos (IME).
- Capturas de teste não vão mais para a galeria.

### Motor opencode bionic (experimental, desligado por padrão)

- opencode 2.4.4 nativo em bionic (`libmtk_engine.so`, 130.949.496 bytes)
  incluído no APK.
- Ativado só por chave de teste manual (Settings.Global `mtk_native_engine=1`);
  com 0 o fluxo Debian/proot continua igual.
- Com a chave ligada o app sobe `serve --service --port 0` e publica
  `service.json` na home do Debian.
- Conhecido: sessões com diretório `/home/<usuário>` falham
  (`LocationNotFoundError`; mapeamento proot <-> nativo pendente).

### Tamanho

- APK 239,1 MB (250.698.553 bytes); a 1.1.5 tinha 187,8 MB (196.926.118 bytes).

## 1.1.5 (build 1105) - 23/12/2026

- Cabeçalho da interface mostra `MOBILE TOOLKIT v1.1`; o atalho da conta do
  Debian na tela de instalação acompanha esse nome.

## 1.1.4 (build 1104) - 23/12/2026

- Prompt do bash passa de `usuario@localhost` para `usuario@mtk` (no
  `/etc/bash.bashrc`, `/etc/skel/.bashrc`, `/root/.bashrc` e nos homes já
  existentes).
- Reinício do aparelho em observação: relatos indicam que acontece também numa
  versão do opencode própria para Termux (binário do opencode, não o app); o app
  segue registrando boot/reboot no diagnóstico para confirmar.

## 1.1.3 (build 1103) - 23/12/2026

- Digitar `su` como usuário comum agora avisa que o root está bloqueado e indica
  `sudo -i` (digite a senha do seu usuário). `sudo su -` e `sudo -i` continuam
  liberados; o `su` real permanece para quem já é root ou para outro usuário.
- O mesmo aviso aparece nas telas de conta do Debian.

## 1.1.2 (build 1102) - 23/12/2026

- Login do Debian só na instalação: com o Debian já instalado, o app abre
  direto no terminal.
- No fim da instalação aparece a tela "conta do Debian" (usuário/senha ou
  `USAR PADRÃO E ENTRAR`); no terminal, a conta é trocada quando quiser em
  AJUSTES > CONTA DO DEBIAN (sem checkbox de login).

## 1.1.1 (build 1101) - 23/12/2026

- Painel SESSÕES: a troca de sessão na TUI agora é guiada pela tela (abre o
  seletor de sessões, busca o id e confirma), com aviso em caso de falha.
- Botão "+ NOVA" cria a sessão nova e mantém a TUI viva.
- Id curto da sessão (`…` + últimos 6 caracteres) no aviso.

## 1.1 (build 1100) - 23/12/2026

- Logs de diagnóstico rotativos e painel DIAGNÓSTICO (boot/reboot, memória,
  disco, crash).
- Anexo por caminho real (sem base64), teto de 500 MB, permissão explícita e
  pasta `_anexos` auto-limpante.
- Conta do Debian: criar/trocar usuário e senha, com sudo e provisionamento do
  home.
