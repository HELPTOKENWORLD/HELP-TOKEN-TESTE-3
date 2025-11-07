# 🤝 Guia de Contribuição

Obrigado por considerar contribuir com o HELP TOKEN! Este documento fornece diretrizes para contribuir com o projeto.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Posso Contribuir?](#como-posso-contribuir)
- [Processo de Desenvolvimento](#processo-de-desenvolvimento)
- [Diretrizes de Estilo](#diretrizes-de-estilo)
- [Processo de Pull Request](#processo-de-pull-request)
- [Reportando Bugs](#reportando-bugs)
- [Sugerindo Melhorias](#sugerindo-melhorias)

## 📜 Código de Conduta

Este projeto e todos os participantes são regidos pelo nosso [Código de Conduta](CODE_OF_CONDUCT.md). Ao participar, você concorda em manter este código.

## 🎯 Como Posso Contribuir?

### 💻 Desenvolvimento

#### Smart Contracts
- Desenvolvimento de novos contratos
- Otimização de gas
- Testes automatizados
- Auditoria de segurança

#### Frontend
- Melhorias na interface do usuário
- Responsividade mobile
- Integração Web3
- Otimização de performance

#### Backend
- APIs e serviços
- Integração com blockchain
- Sistema de monitoramento
- Banco de dados

### 📝 Documentação

- Melhorias no README
- Tutoriais e guias
- Documentação técnica
- Tradução de conteúdo

### 🎨 Design

- UI/UX design
- Identidade visual
- Ícones e ilustrações
- Animações

### 🐛 Bugs e Issues

- Reportar bugs
- Corrigir bugs existentes
- Melhorar mensagens de erro
- Testes de qualidade

## 🔄 Processo de Desenvolvimento

### 1. Fork o Repositório

```bash
# Clone seu fork
git clone https://github.com/SEU-USUARIO/HELP-TOKEN-TESTE-3.git
cd HELP-TOKEN-TESTE-3

# Adicione o repositório original como upstream
git remote add upstream https://github.com/HELPTOKENWORLD/HELP-TOKEN-TESTE-3.git
```

### 2. Crie uma Branch

```bash
# Atualize sua branch main
git checkout main
git pull upstream main

# Crie uma nova branch
git checkout -b feature/minha-feature
# ou
git checkout -b fix/meu-bug
```

### 3. Faça suas Alterações

- Escreva código limpo e bem documentado
- Siga as diretrizes de estilo
- Adicione testes quando aplicável
- Atualize a documentação

### 4. Commit suas Mudanças

```bash
# Adicione os arquivos modificados
git add .

# Faça o commit com mensagem descritiva
git commit -m "feat: adiciona nova funcionalidade X"
```

#### Convenção de Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - Nova funcionalidade
- `fix:` - Correção de bug
- `docs:` - Mudanças na documentação
- `style:` - Formatação, ponto e vírgula, etc
- `refactor:` - Refatoração de código
- `test:` - Adição ou correção de testes
- `chore:` - Tarefas de manutenção

### 5. Push para seu Fork

```bash
git push origin feature/minha-feature
```

### 6. Abra um Pull Request

- Vá para o repositório original no GitHub
- Clique em "New Pull Request"
- Selecione sua branch
- Preencha o template de PR
- Aguarde a revisão

## 📐 Diretrizes de Estilo

### Solidity (Smart Contracts)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

/**
 * @title Nome do Contrato
 * @dev Descrição do contrato
 */
contract MeuContrato {
    // Variáveis de estado
    uint256 public minhaVariavel;

    // Eventos
    event MeuEvento(address indexed usuario, uint256 valor);

    // Modificadores
    modifier apenasOwner() {
        require(msg.sender == owner, "Apenas owner");
        _;
    }

    // Funções
    function minhaFuncao(uint256 _valor) external apenasOwner {
        minhaVariavel = _valor;
        emit MeuEvento(msg.sender, _valor);
    }
}
```

### JavaScript

```javascript
// Use camelCase para variáveis e funções
const minhaVariavel = 10;

function minhaFuncao(parametro) {
    // Código bem comentado
    return parametro * 2;
}

// Use const/let ao invés de var
const resultado = minhaFuncao(5);
```

### HTML/CSS

```html
<!-- Use indentação de 2 espaços -->
<div class="container">
  <h1 class="title">Título</h1>
  <p class="description">Descrição</p>
</div>
```

```css
/* Use kebab-case para classes */
.minha-classe {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

## 🔍 Processo de Pull Request

### Checklist antes de Submeter

- [ ] O código compila sem erros
- [ ] Todos os testes passam
- [ ] Código segue as diretrizes de estilo
- [ ] Documentação foi atualizada
- [ ] Commits seguem a convenção
- [ ] Branch está atualizada com main

### Template de Pull Request

```markdown
## Descrição
Breve descrição das mudanças

## Tipo de Mudança
- [ ] Bug fix
- [ ] Nova funcionalidade
- [ ] Breaking change
- [ ] Documentação

## Como Testar
Passos para testar as mudanças

## Checklist
- [ ] Código testado localmente
- [ ] Testes adicionados/atualizados
- [ ] Documentação atualizada
- [ ] Sem warnings de compilação
```

### Processo de Revisão

1. **Revisão Automática** - CI/CD verifica testes e linting
2. **Revisão de Código** - Mantainers revisam o código
3. **Discussão** - Feedback e sugestões
4. **Aprovação** - Após aprovação, merge é feito
5. **Deploy** - Mudanças são implantadas

## 🐛 Reportando Bugs

### Antes de Reportar

- Verifique se o bug já foi reportado
- Teste na versão mais recente
- Colete informações sobre o bug

### Template de Bug Report

```markdown
**Descrição do Bug**
Descrição clara e concisa do bug

**Como Reproduzir**
1. Vá para '...'
2. Clique em '...'
3. Role até '...'
4. Veja o erro

**Comportamento Esperado**
O que deveria acontecer

**Screenshots**
Se aplicável, adicione screenshots

**Ambiente**
- OS: [ex: Windows 10]
- Browser: [ex: Chrome 96]
- Versão: [ex: 1.0.0]

**Informações Adicionais**
Qualquer outra informação relevante
```

## 💡 Sugerindo Melhorias

### Template de Feature Request

```markdown
**Sua sugestão está relacionada a um problema?**
Descrição clara do problema

**Descreva a solução que você gostaria**
Descrição clara da solução proposta

**Descreva alternativas consideradas**
Outras soluções que você considerou

**Contexto Adicional**
Qualquer outro contexto sobre a sugestão
```

## 🎓 Recursos para Aprender

### Blockchain & Solidity
- [Solidity Documentation](https://docs.soliditylang.org/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [Ethereum Development](https://ethereum.org/en/developers/)

### Web3 Development
- [Web3.js Documentation](https://web3js.readthedocs.io/)
- [Ethers.js Documentation](https://docs.ethers.io/)
- [Hardhat Documentation](https://hardhat.org/getting-started/)

### Git & GitHub
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)

## 🏆 Reconhecimento

Todos os contribuidores serão reconhecidos no projeto:

- Nome listado no README
- Badge de contribuidor
- Menção nas release notes
- Tokens HELP como recompensa (após lançamento)

## 📞 Precisa de Ajuda?

- 💬 **Discord:** [Em breve]
- 📧 **E-mail:** helptokenworld@gmail.com
- 🐛 **Issues:** [GitHub Issues](https://github.com/HELPTOKENWORLD/HELP-TOKEN-TESTE-3/issues)

---

**Obrigado por contribuir com o HELP TOKEN! Juntos estamos transformando o mundo! 🌍💚**
