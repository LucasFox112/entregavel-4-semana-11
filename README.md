# Entregável 4 – Semana 11
## Lifting State Up e useEffect

Este projeto é um gerenciador de tarefas feito com React e Vite.

### O que foi feito

- O componente `App` guarda a lista de tarefas no estado.
- O componente `Formulario` recebe a função `aoAdicionar` por props.
- O componente `Lista` recebe as tarefas por props.
- É possível adicionar, concluir e remover tarefas.
- O `useEffect` atualiza o título da aba com a quantidade de tarefas pendentes.
- Outro `useEffect` inicia um contador de tempo e limpa o intervalo no cleanup.

### Como executar

1. Instale o Node.js.
2. Abra a pasta do projeto no VS Code.
3. Abra o terminal dentro da pasta.
4. Digite `npm install`.
5. Depois digite `npm run dev`.
6. Abra no navegador o endereço que aparecer no terminal.

### Reflexão

**O que acontece se omitirmos o array de dependências do useEffect?**

Se não colocarmos o array de dependências, o efeito será executado depois de cada renderização do componente. Isso pode causar atualizações repetidas e prejudicar o funcionamento da aplicação.

**Qual a importância da função de limpeza (cleanup) no React?**

A função de limpeza serve para encerrar tarefas que continuam funcionando, como timers e eventos. Neste projeto, usamos `clearInterval` para parar o contador quando o componente é desmontado. Isso evita que o intervalo continue rodando sem necessidade.

### Tecnologias

- React
- Vite
- JavaScript
- CSS
