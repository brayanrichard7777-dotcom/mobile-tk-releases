# Mobile TK — releases

APKs oficiais do **Mobile TK** (Android).

## Baixar

Escolha a versão em [Releases](../../releases). Cada versão tem o seu APK anexado
(`MobileTK-<versão>.apk`) e as versões anteriores continuam disponíveis.

## Instalar

- **No aparelho:** abra o APK baixado e confirme a instalação (permita
  "instalar apps desconhecidos" para o navegador/gerenciador de arquivos).
- **Via ADB:** `adb install -r MobileTK-<versão>.apk`

Todas as versões são assinadas com a mesma chave: atualizar por cima
(`adb install -r` ou abrir o APK novo com a versão antiga instalada) preserva
os dados do app (Debian, arquivos e configurações).

## Notas das versões (correções)

Histórico completo e detalhado: [CHANGELOG.md](CHANGELOG.md).

### 1.2 (build 1200)

- Pacote visual 1.2: diálogos viram bottom sheets, abas em chip, fio accent sob
  o cabeçalho e bolha COPIAR na barra auxiliar; "+ NOVA" arredondada, alvos de
  toque de 48 dp, contraste AA nos 6 temas e piso tipográfico 12/13 sp.
- LOJA: catálogo completo (372 ferramentas) com ícones; corrigida a loja vazia.
- Painel SESSÕES: troca de sessão e STOP com controle nativo da TUI (plugin
  `mtk-control`, com fallback automático).
- Sessão de IA preservada ao voltar do segundo plano e teclado com
  composição/acentos (IME).
- Motor opencode 2.4.4 nativo em bionic (`libmtk_engine.so`) incluído no APK:
  experimental, desligado por padrão (sem opção na interface); o fluxo
  Debian/proot continua o mesmo.
- Conhecido: o motor nativo ainda não cobre sessões com diretório
  `/home/<usuário>` (mapeamento proot <-> nativo pendente).

### 1.1.5 (build 1105)

- Cabeçalho da interface mostra `MOBILE TOOLKIT v1.1`; o atalho da conta do
  Debian na tela de instalação acompanha esse nome.

### 1.1.4 (build 1104)

- Prompt do bash passa de `usuario@localhost` para `usuario@mtk` (no
  `/etc/bash.bashrc`, `/etc/skel/.bashrc`, `/root/.bashrc` e nos homes já
  existentes).
- Reinício do aparelho em observação: relatos indicam que acontece também numa
  versão do opencode própria para Termux (binário do opencode, não o app); o app
  segue registrando boot/reboot no diagnóstico para confirmar.

### 1.1.3 (build 1103)

- Digitar `su` como usuário comum agora avisa que o root está bloqueado e indica
  `sudo -i` (digite a senha do seu usuário). `sudo su -` e `sudo -i` continuam
  liberados; o `su` real permanece para quem já é root ou para outro usuário.
- O mesmo aviso aparece nas telas de conta do Debian.

### 1.1.2 (build 1102)

- Login do Debian só na instalação: com o Debian já instalado, o app abre
  direto no terminal.
- No fim da instalação aparece a tela "conta do Debian" (usuário/senha ou
  `USAR PADRÃO E ENTRAR`); no terminal, a conta é trocada quando quiser em
  AJUSTES > CONTA DO DEBIAN (sem checkbox de login).

### 1.1.1 (build 1101)

- Painel SESSÕES: a troca de sessão na TUI agora é guiada pela tela (abre o
  seletor de sessões, busca o id e confirma), com aviso em caso de falha.
- Botão "+ NOVA" cria a sessão nova e mantém a TUI viva.
- Id curto da sessão (`…` + últimos 6 caracteres) no aviso.

### 1.1 (build 1100)

- Logs de diagnóstico rotativos e painel DIAGNÓSTICO (boot/reboot, memória,
  disco, crash).
- Anexo por caminho real (sem base64), teto de 500 MB, permissão explícita e
  pasta `_anexos` auto-limpante.
- Conta do Debian: criar/trocar usuário e senha, com sudo e provisionamento do
  home.
