🚀 Desafios Práticos de JavaScript (Próximos Passos)

Estes exercícios foram selecionados para consolidar os conceitos de **Manipulação do DOM**, **Tratamento de Eventos** e **Controle de Fluxo** aprendidos nesta aula.
Exercício 1: Calculadora de IMC (Índice de Massa Corporal)

Ideia Central: Ferramenta que aplica a fórmula $IMC = \frac{Peso}{Altura^{2}}$ e apresenta uma classificação visual.

    Captura de Dados: Obter **Peso** (kg) e **Altura** (m) via document.getElementById().
    Funcionalidade: Implementar o cálculo, garantir a **Validação** de números positivos e usar condicionais (`if/else if`) para **Classificação** (Peso Normal, Sobrepeso, etc.).
    Feedback Visual: Mudar cor e texto no DOM conforme a faixa de risco.

Exercício 2: Lâmpada Liga e Desliga

Ideia Central: Demonstrar a manipulação de atributos de um elemento único no DOM em resposta a eventos de clique.

    Tratamento de Eventos: Anexar ouvintes aos botões "Ligar" e "Desligar".
    Mudança de Estado: Mudar o estado da lâmpada (acesa/apagada) alterando o atributo **src** da imagem ou adicionando/removendo **classes CSS** de estilo.

Exercício 3: Semáforo

Ideia Central: Criar um sistema de estados que alterna entre **vermelho, amarelo e verde** usando cliques manuais e transição automática.

    Controle de Estados: Usar **classes CSS** distintas para cada cor e botões para o controle manual.
    Modo Automático: Utilizar **setInterval()** ou **setTimeout()** para gerenciar os tempos de transição de cores em loop. O modo deve ser interrompido por **clearInterval()**.

Exercício 5: To Do List (Gerenciador de Tarefas Simples)

Ideia Central: Gerenciamento dinâmico de listas, focando na criação, marcação e exclusão de itens (CRUD básico no DOM).

    Inserção de Tarefas: Usar **document.createElement()** e **pai.appendChild()** para adicionar novos itens <li> na lista.
    Marcar como Concluído: Aplicar uma classe CSS (`text-decoration: line-through`) ao clicar no texto da tarefa.
    Excluir Tarefa: Anexar um ouvinte ao botão "Excluir" que utiliza o método **element.remove()**.

Exercício 6: DRUMS KIT (Bateria Eletrônica)

Ideia Central: Criar interatividade que reage a **entradas do teclado** e usa a API de áudio do navegador para reproduzir sons.

    Resposta ao Teclado: Anexar um ouvinte de evento **keydown** (tecla pressionada) ao documento e usar **event.key** para identificar a tecla.
    Mapeamento e Áudio: Associar as teclas (A, S, D, F, G, H, J, K, L) aos arquivos de áudio correspondentes (A: "boom.wav", S: "clap.wav", D: "hihat.wav", F: "kick.wav", G: "openhat.wav", H: "ride.wav", J: "snare.wav", K: "tink.wav", L: "tom.wav").
    Reprodução: Tocar o som usando **new Audio('caminho/do/som.wav').play()**.
    Feedback Visual: Adicionar e remover uma classe CSS rapidamente para simular o efeito "pressionado" no elemento da bateria.

