# 📧 Migração de E-mails com imapsync

Guia detalhado para migrar e-mails entre servidores IMAP

## 📋 Sobre o imapsync

O **imapsync** é uma ferramenta de linha de comando que copia caixas de e-mail de um servidor IMAP para outro, preservando:
- ✅ Estrutura de pastas
- ✅ Datas originais
- ✅ Status de leitura (lido/não lido)
- ✅ Flags e marcadores

---

## 🔧 Pré-requisitos

Antes de iniciar, você precisa:

### Informações do Servidor de Origem (Host 1)
- Servidor IMAP (ex: `mail.dominioantigo.com.br`)
- Usuário (ex: `usuario@dominioantigo.com.br`)
- Senha da conta

### Informações do Servidor de Destino (Host 2)
- Servidor IMAP (ex: `imap.novodominio.com`)
- Usuário (ex: `usuario@novodominio.com.br`)
- Senha da conta
- **Importante:** A conta de destino já deve estar criada no servidor

### Ambiente
- Acesso a terminal Linux (Ubuntu/Debian), macOS ou WSL no Windows

---

## 📦 Instalação

### Método A: Gerenciador de Pacotes (Recomendado)

#### Ubuntu/Debian/WSL
```bash
sudo apt update
sudo apt install imapsync
```

#### macOS (Homebrew)
```bash
brew install imapsync
```

### Método B: Instalação Manual

Se o método A falhar, baixe o script diretamente:

```bash
cd ~
wget https://raw.githubusercontent.com/imapsync/imapsync/master/imapsync
chmod +x imapsync
sudo mv imapsync /usr/local/bin/
```

---

## 📚 Instalação de Dependências (Método B)

Se você usou a instalação manual, instale as dependências Perl:

```bash
sudo apt install -y \
  libmail-imapclient-perl \
  libdigest-hmac-perl \
  libterm-readkey-perl \
  libfile-copy-recursive-perl \
  libio-socket-ssl-perl \
  libauthen-ntlm-perl \
  libunicode-string-perl \
  libdata-uniqid-perl \
  libjson-perl \
  libdist-checkconflicts-perl
```

---

## 🔐 Preparação (Segurança)

**Nunca coloque senhas diretamente na linha de comando!** Use arquivos de senha:

```bash
# Crie os arquivos de senha
echo 'sua_senha_origem' > ~/passfile1
echo 'sua_senha_destino' > ~/passfile2

# Restrinja as permissões (recomendado)
chmod 600 ~/passfile1 ~/passfile2
```

---

## 🚀 Executando a Migração

### Fase 1: Simulação (--dry)

Sempre teste primeiro com `--dry` para verificar se tudo funciona:

```bash
imapsync \
  --host1 mail.dominioantigo.com.br \
  --user1 usuario@dominioantigo.com.br \
  --passfile1 ~/passfile1 \
  --host2 imap.uhserver.com \
  --user2 usuario@novodominio.com.br \
  --passfile2 ~/passfile2 \
  --ssl1 --ssl2 \
  --dry
```

**Analise a saída:**
- ✅ Se ver lista de e-mails com `(not really since --dry mode)` e resumo de sucesso → prossiga
- ❌ Se aparecer `AUTHENTICATIONFAILED` → veja [Troubleshooting](#-troubleshooting)

### Fase 2: Migração Real

Se a simulação foi bem-sucedida, remova apenas o `--dry`:

```bash
imapsync \
  --host1 mail.dominioantigo.com.br \
  --user1 usuario@dominioantigo.com.br \
  --passfile1 ~/passfile1 \
  --host2 imap.uhserver.com \
  --user2 usuario@novodominio.com.br \
  --passfile2 ~/passfile2 \
  --ssl1 --ssl2
```

⏳ **Aguarde a conclusão.** Não feche o terminal durante o processo.

---

## 🔍 Troubleshooting

### ❌ Erro: `AUTHENTICATIONFAILED`

**Causa:** Provedor de destino bloqueando acesso IMAP de aplicativos externos.

**Solução:**
1. Acesse o painel de controle do provedor
2. Vá até as configurações da conta de e-mail
3. Ative uma destas opções:
   - "Permitir acesso POP3/IMAP"
   - "Habilitar acesso via aplicativos"
   - "Acesso a aplicativos externos"
3. Se usar 2FA, gere uma "Senha de Aplicativo" e use-a no `passfile2`

### ❌ Erro: `Can't locate Digest/HMAC_SHA1.pm`

**Causa:** Dependência Perl faltando (instalação manual).

**Solução:**
```bash
# O nome do módulo vira o nome do pacote
# Digest::HMAC_SHA1 → libdigest-hmac-perl
# Mail::IMAPClient → libmail-imapclient-perl

sudo apt install libdigest-hmac-perl
```

### ❌ Erro: `--passfile1: command not found`

**Causa:** Espaço em branco após a barra invertida `\`.

**Solução:** A barra `\` deve ser o **último caractere** da linha, sem espaços depois.

---

### 3. Limpeza
Remova os arquivos de senha:
```bash
rm ~/passfile1 ~/passfile2
```

---

## 📝 Notas Importantes

- ⚠️ Sempre faça backup antes de qualquer migração
- 📊 O imapsync mostra progresso em tempo real no terminal
- ♻️ É seguro executar múltiplas vezes - ele ignora e-mails já copiados
- 🌍 Funciona com qualquer provedor que suporte IMAP

---

## 🔗 Links Úteis

- [Documentação Oficial do imapsync](https://imapsync.lamiral.info/)
- [Repositório GitHub](https://github.com/imapsync/imapsync)
- [FAQ e Casos de Uso](https://imapsync.lamiral.info/#doc)

---

## 📄 Licença

O imapsync é desenvolvido por Gilles LAMIRAL e está disponível sob licença própria.

---