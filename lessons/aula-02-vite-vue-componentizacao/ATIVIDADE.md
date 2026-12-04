# Laboratório guiado — Componentização com Vue 3

Trabalhe em dupla. O objetivo é reconhecer responsabilidades, criar componentes e explicar a composição da interface.

> **Antes de começar:** não execute `npm create vite@latest`. O projeto já está configurado. A saída de versão do Vite mostrada nos slides é ilustrativa; neste material são usados Node.js `24.19.0` LTS e Vite `8.2.1`.

## 1. Escolher a rota de execução

Marque a opção usada pela dupla:

- [x] **Rota A — npm:** desenvolvimento completo, com recompilação e HMR;
- [ ] **Rota B — Python:** visualização do build pronto em `dist/`.

### Rota A — npm

```powershell
npm ci
npm run dev
```

Abra a URL exibida e mantenha o terminal do Vite ativo.

### Rota B — Python 3

```powershell
py -m http.server 8000 --directory dist
```

Se `py` não for reconhecido:

```powershell
python -m http.server 8000 --directory dist
```

Abra `http://localhost:8000` ou a URL exibida. Não remova `--directory dist`.

**Limite da rota Python:** ela apresenta a versão já compilada e não recompila arquivos `.vue`. O estudante sem npm participa da leitura, da divisão de responsabilidades e da edição do código-fonte. A dupla valida as mudanças em uma máquina com npm ou solicita ao professor que execute `npm run build`.

## 2. Localizar o fluxo principal

Siga esta ordem no editor:

1. `index.html` — localize `#app`;
2. `src/main.js` — identifique os três imports e o `mount`;
3. `src/App.vue` — localize imports e tags dos componentes;
4. `src/components/` — relacione cada arquivo à região correspondente da tela.

## 3. Comparar antes e depois

O arquivo [`docs/App-monolitico.vue`](./docs/App-monolitico.vue) reúne cabeçalho, card e rodapé em um único componente. Compare-o com o `src/App.vue` atual e responda:

1. Quais responsabilidades foram separadas?
2. Que arquivos podem ser compreendidos isoladamente?
3. Em que situação criar componentes demais também poderia atrapalhar?

### Reconstrução guiada — rota npm

Esta etapa é obrigatória para quem estiver usando npm:

1. mantenha uma cópia de `src/App.vue` aberta para consulta;
2. copie o conteúdo de `docs/App-monolitico.vue` para `src/App.vue`;
3. salve e confirme que a página continua funcionando como um componente único;
4. reconecte progressivamente:

   1. `AppHeader.vue`;
   2. `ProjectCard.vue`;
   3. `AppFooter.vue`;
   4. imports e uso das três tags em `App.vue`.

5. a cada componente conectado, remova de `App.vue` o trecho monolítico correspondente;
6. personalize pelo menos um texto de cada componente;
7. confirme que `App.vue` possui os três imports, incluindo:

   ```javascript
   import ProjectCard from './components/ProjectCard.vue'
   ```

### Percurso equivalente — rota Python

Quem estiver apenas com Python deve:

1. abrir a versão pronta em `dist/`;
2. comparar `docs/App-monolitico.vue` com `src/App.vue`;
3. identificar, por escrito, qual trecho foi transferido para cada componente;
4. personalizar pelo menos um texto em cada arquivo de `src/components/`;
5. solicitar ao professor ou a uma dupla com npm a execução de `npm run build` para validar as alterações.

## 4. Observar a anatomia de um SFC

Em cada arquivo `.vue`, localize:

- `<template>`: estrutura apresentada;
- `<script setup>`: imports usados por `App.vue`;
- `<style scoped>`: estilos limitados ao componente.

Nem todo componente precisa conter as três regiões. Nesta versão, apenas `App.vue` precisa do bloco de script.

## 5. Validar a alteração conforme a rota

### Com npm: verificar HMR

1. altere uma frase em `AppHeader.vue`;
2. salve o arquivo;
3. observe a atualização automática no navegador;
4. confirme que o Console continua sem erros;
5. desfaça a alteração ou adapte o texto ao projeto da equipe.

### Com Python: comparar fonte e build

1. localize no build a região produzida por `AppHeader.vue`;
2. altere a frase no arquivo-fonte `src/components/AppHeader.vue`;
3. explique por que a página aberta ainda não mudou;
4. peça a uma máquina com npm para executar `npm run build`;
5. reinicie ou recarregue o servidor Python e confirme a alteração.

## 6. Revisão por pares

Para cada componente, verifique:

- [x] nome coerente com a responsabilidade;
- [x] arquivo na pasta `src/components/`;
- [x] import correto em `App.vue`;
- [x] tag usada no template;
- [x] conteúdo visível no navegador;
- [x] ausência de erros no Console.

## 7. Registrar o incremento

Depois de validar o projeto, registre o trabalho:

```powershell
git status
git add .
git commit -m "feat: componentiza prototipo web com vue"
git log -1 --oneline
```

## 8. Definição de pronto

### Critérios comuns

- [x] aplicação aberta por HTTP, usando Vite (conforme validação relatada pela dupla);
- [x] três componentes filhos em arquivos `.vue`;
- [x] `App.vue` importando e usando os três;
- [x] pelo menos um texto personalizado em cada componente;
- [x] interface renderizada corretamente (conforme validação relatada pela dupla);
- [x] árvore de componentes documentada e explicável pela dupla;
- [x] Console sem erros visíveis (conforme validação relatada pela dupla);
- [x] commit local informado pela dupla: `4a8fc4a`; alterações publicadas neste repositório no commit `df67a56`. A cópia local deve continuar sendo conferida com `git log -1 --oneline`.

### Evidência da rota npm

- [x] reconstrução iniciada a partir de `docs/App-monolitico.vue` (conforme execução relatada pela dupla);
- [x] HMR observado (conforme execução relatada pela dupla);
- [x] `npm run build` concluído sem erros (18 módulos, 295 ms, conforme execução relatada pela dupla).

### Evidência da rota Python

Não aplicável: escolhemos a rota npm.

- [ ] build de referência servido a partir de `dist/`;
- [ ] diferença entre código-fonte e build explicada;
- [ ] alteração no fonte validada posteriormente por uma máquina com npm ou apresentada ao professor para validação.

## 9. Ticket de saída

Responda individualmente em até quatro linhas:

1. Qual ferramenta é o framework e qual organiza o ambiente de desenvolvimento?
2. Por que `AppHeader.vue` é um componente, e não apenas “mais um arquivo”?
3. Qual evidência mostra que o protótipo foi realmente componentizado?
4. Qual rota a dupla utilizou e qual limitação ela possui?

## Próxima aula

O botão ainda é estático. Na Aula 3 investigaremos:

- como enviar dados diferentes para componentes;
- como comunicar que algo aconteceu;
- como guardar e atualizar valores da interface.

Até lá, **não** é necessário adicionar `props`, `emit`, `ref`, `reactive` ou `@click` a este projeto.


## Registro da dupla

- Rayssa Gabriela Morais — https://github.com/rayssa-gm
- Kêmilly Beatriz Castro dos Santos — https://github.com/kemilly-creator

### Projeto: Conectando Ideias

Rota utilizada: npm.

### Comparação antes e depois

1. Foram separadas as responsabilidades do cabeçalho, cartão e rodapé.
2. AppHeader.vue, ProjectCard.vue e AppFooter.vue podem ser compreendidos isoladamente.
3. Componentes pequenos demais podem dificultar a leitura e aumentar a complexidade sem necessidade.

### Fluxo da aplicação

O index.html contém o elemento #app.
O main.js importa createApp, style.css e App.vue, e monta a aplicação em #app.
O App.vue importa e organiza os três componentes filhos.

### Árvore de componentes

- App.vue
  - AppHeader.vue: cabeçalho e apresentação.
  - ProjectCard.vue: conteúdo principal do projeto.
  - AppFooter.vue: identificação e rodapé.

### Anatomia dos componentes

- template: estrutura da interface.
- script setup: imports e lógica quando necessários.
- style scoped: estilos limitados ao componente.

### Evidências técnicas informadas pela dupla

Os testes foram realizados no computador de Rayssa, em uma cópia local do repositório, conforme confirmação da dupla.

- Reconstrução iniciada pela versão monolítica.
- Reconexão progressiva dos três componentes.
- Personalização dos textos com o tema Conectando Ideias.
- Aplicação validada em http://localhost:5176/.
- HMR confirmado conforme relato de Rayssa.
- Console sem erros visíveis conforme relato de Rayssa; a evidência visual não foi anexada a esta revisão.
- Build final informado: 18 módulos, concluído em 295 ms.
- Ambiente informado: Node.js 26.7.0, npm 11.19.0 e Vite 8.2.1.
- Rota Python: não aplicável à execução escolhida.

### Segurança das dependências

O npm audit fix atualizou source-map-js para 1.3.0.
Segundo o registro da dupla, as vulnerabilidades diminuíram de quatro para três.
As versões originais do Vue e Vite foram preservadas.
Restaram três vulnerabilidades, de severidade alta conforme relato anterior da dupla. O relatório detalhado não foi disponibilizado para identificar os avisos e avaliar correções compatíveis.
Não foi utilizado npm audit fix --force.

### Ticket de saída — respostas individuais

**Kêmilly Beatriz Castro dos Santos — kemilly-creator (confirmado em 03/12/2026)**

1. O Vue é o framework, enquanto o Vite organiza o ambiente de desenvolvimento.
2. Porque possui uma responsabilidade própria, sendo responsável pelo cabeçalho da aplicação.
3. O App.vue importa e utiliza três componentes separados, cada um com sua própria responsabilidade.
4. Utilizamos a rota npm, que permite a atualização automática da aplicação, mas depende do Node.js e das dependências instaladas.

**Rayssa Gabriela Morais — rayssa-gm (respostas confirmadas em 03/12/2026, conforme informado pela dupla)**

1. Vue é o framework utilizado para construir a interface, e Vite é a ferramenta que auxilia no desenvolvimento da aplicação.
2. Porque o AppHeader.vue possui uma função específica e pode ser utilizado e editado separadamente.
3. A divisão do código em três componentes independentes, importados e utilizados no App.vue, comprova a componentização.
4. Escolhemos a rota npm, que permite visualizar as alterações automaticamente, mas necessita do Node.js e das dependências instaladas.

### Revisão por pares

Revisão realizada e confirmada pela dupla em 03/12/2026. Os seis critérios da seção 6 foram atendidos por AppHeader.vue, ProjectCard.vue e AppFooter.vue (18 de 18 verificações), incluindo a visualização no navegador e a ausência de erros no Console, conforme confirmação da dupla.

### Verificação complementar

A dupla confirmou os resultados da execução original no computador de Rayssa. Não foi realizada validação independente adicional. Os registros originais do terminal podem ser solicitados à colega, se necessário.

### Conferência final dos arquivos publicados

Os arquivos publicados foram comparados com o material oficial da Aula 02 em 03/12/2026. A estrutura de montagem, os três componentes, os textos personalizados, os estilos, os imports e as versões das dependências foram conferidos. O botão permanece estático. A revisão por pares e os dois tickets estão confirmados. A compilação original relatada pela dupla permanece como evidência da rota npm. Os cinco arquivos de código e dependências alterados pelo PATCH correspondem aos identificadores de conteúdo previstos no arquivo original; a documentação contém os registros do PATCH e as confirmações posteriores. Não foi realizada nova compilação independente. O relatório detalhado do npm audit ainda não foi conferido.
