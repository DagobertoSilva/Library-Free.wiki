## Fluxo de Branches
Um bom fluxo de branches ajuda a manter o projeto organizado, com separação entre desenvolvimento, testes e produção.

### _**main**_
Descrição: Branch principal (estável), que representa a versão em produção ou a última versão funcional do projeto.

Quando usar: Nunca desenvolva diretamente aqui. Apenas faça merge de versões estáveis.

Merge de: release ou hotfix.

### **_develop_**
Descrição: Branch onde ocorre o desenvolvimento contínuo. Funciona como uma base para novas funcionalidades.

Quando usar: Toda nova funcionalidade parte daqui. É o ambiente de integração.

Merge de: feature/US*

Merge para: main (através de uma release)

### _**feature/US0024**_
Descrição: Branch criada a partir de develop para trabalhar em uma nova funcionalidade ou melhoria.

Quando usar: Sempre que for implementar algo novo (ex: uma tela, uma API, etc.).

Merge para: develop

Exemplo de nomes:
feature/US0024, feature/US0015, feature/US0010

### **_release/<versao>_**
Descrição: Branch usada para preparar uma nova versão do sistema. Aqui são feitos ajustes finais antes de ir para produção.

Quando usar: Quando o projeto estiver pronto para ser lançado e precisa de testes finais.

Merge para: main e develop

### **_hotfix/<correcao>_**
Descrição: Branch usada para corrigir problemas críticos em produção.

Quando usar: Quando precisa resolver bugs urgentes encontrados na versão em produção.

Merge para: main e develop

### Como criar uma nova branch
Abra o terminal (ou Git Bash) e execute:

```
# Atualize a base
git checkout develop
git pull origin develop
```
```
# Crie e vá para a nova branch
git checkout -b feature/nome-da-feature
```

Exemplo real:
```
git checkout -b feature/editar-livros

# Depois de terminar sua tarefa, adicione e comite normalmente
git add .
git commit -m "Implementa edição de livros"

# Sobe a branch para o repositório
git push origin feature/editar-livros
```

## Dica
Sempre use nomes descritivos para suas branches. Bons nomes facilitam o entendimento do que está sendo feito e ajudam em revisões de código (pull requests).