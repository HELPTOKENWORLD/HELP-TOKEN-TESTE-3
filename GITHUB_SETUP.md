# 📝 Instruções para Configurar o Repositório GitHub

## Passo 1: Criar o Repositório

1. Acesse [GitHub](https://github.com)
2. Clique em "New Repository"
3. Nome do repositório: `HELP-TOKEN-TESTE-3`
4. Descrição: `HELP TOKEN - Transformando Criptomoedas em Esperança Real`
5. Marque como **Public**
6. **NÃO** inicialize com README (já temos um)
7. Clique em "Create Repository"

## Passo 2: Fazer Upload dos Arquivos

### Opção A: Via Interface Web do GitHub

1. No repositório criado, clique em "uploading an existing file"
2. Arraste todos os arquivos da pasta `HELP-TOKEN-TESTE-3`
3. Adicione uma mensagem de commit: "Initial commit - HELP TOKEN website"
4. Clique em "Commit changes"

### Opção B: Via Git Command Line

```bash
# Navegue até a pasta do projeto
cd HELP-TOKEN-TESTE-3

# Inicialize o repositório Git
git init

# Adicione todos os arquivos
git add .

# Faça o primeiro commit
git commit -m "Initial commit - HELP TOKEN website"

# Adicione o repositório remoto
git remote add origin https://github.com/HELPTOKENWORLD/HELP-TOKEN-TESTE-3.git

# Envie os arquivos
git branch -M main
git push -u origin main
```

## Passo 3: Configurar GitHub Pages

1. No repositório, vá em **Settings**
2. No menu lateral, clique em **Pages**
3. Em "Source", selecione **main** branch
4. Clique em **Save**
5. Aguarde alguns minutos
6. O site estará disponível em: `https://helptokenworld.github.io/HELP-TOKEN-TESTE-3/`

## Passo 4: Adicionar a Logo

1. Copie o arquivo `image.png.png` para a pasta `assets/`
2. Renomeie para `logo.png`
3. Faça commit e push:

```bash
git add assets/logo.png
git commit -m "Add logo image"
git push
```

## Passo 5: Atualizar o index.html

1. Substitua o conteúdo do `index.html` pelo conteúdo completo do arquivo `_help-token-website.html`
2. Atualize as referências de imagem de `image.png.png` para `assets/logo.png`
3. Faça commit e push:

```bash
git add index.html
git commit -m "Update website with complete content"
git push
```

## Passo 6: Configurar Proteções

1. Vá em **Settings** > **Branches**
2. Adicione uma regra de proteção para a branch `main`:
   - Require pull request reviews before merging
   - Require status checks to pass before merging
   - Include administrators

## Passo 7: Adicionar Colaboradores (Opcional)

1. Vá em **Settings** > **Collaborators**
2. Clique em "Add people"
3. Adicione os membros da equipe

## Passo 8: Configurar Issues e Projects

1. Vá em **Settings**
2. Marque as opções:
   - ✅ Issues
   - ✅ Projects
   - ✅ Discussions (opcional)

## Arquivos Importantes

- ✅ `README.md` - Documentação principal
- ✅ `LICENSE` - Licença MIT
- ✅ `CONTRIBUTING.md` - Guia de contribuição
- ✅ `CODE_OF_CONDUCT.md` - Código de conduta
- ✅ `SECURITY.md` - Política de segurança
- ✅ `.gitignore` - Arquivos ignorados
- ✅ `package.json` - Metadados do projeto
- ✅ `index.html` - Site oficial

## Próximos Passos

1. ✅ Criar repositório no GitHub
2. ✅ Fazer upload dos arquivos
3. ✅ Configurar GitHub Pages
4. ✅ Adicionar logo
5. ✅ Atualizar index.html com conteúdo completo
6. 🔜 Desenvolver smart contracts
7. 🔜 Criar documentação técnica
8. 🔜 Configurar CI/CD
9. 🔜 Realizar auditoria de segurança
10. 🔜 Lançar o token

## Comandos Git Úteis

```bash
# Ver status dos arquivos
git status

# Adicionar arquivos específicos
git add arquivo.txt

# Adicionar todos os arquivos
git add .

# Fazer commit
git commit -m "Mensagem do commit"

# Enviar para o GitHub
git push

# Atualizar do GitHub
git pull

# Ver histórico de commits
git log

# Criar nova branch
git checkout -b nome-da-branch

# Mudar de branch
git checkout nome-da-branch

# Mesclar branches
git merge nome-da-branch
```

## Suporte

Se precisar de ajuda:
- 📧 E-mail: helptokenworld@gmail.com
- 💻 GitHub Issues: https://github.com/HELPTOKENWORLD/HELP-TOKEN-TESTE-3/issues

---

**Boa sorte com o projeto HELP TOKEN! 🌍💚**
