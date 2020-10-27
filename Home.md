# LinguagemSimples Wiki!


## Desenvolvimento

O projeto foi desenvolvido de maneira semelhante a indicada nos tutoriais disponíveis no [repositório da disciplina](https://github.com/dlucredio/cursocompiladores):
* [Analisador Léxico](https://github.com/dlucredio/cursocompiladores/blob/master/exemplosCodigo/Compiladores.T%C3%B3pico02.An%C3%A1lise%20L%C3%A9xica.roteiro.md#demonstra%C3%A7%C3%A3o-4--analisador-l%C3%A9xico-com-antlr)
* [Analisador Sintático](https://github.com/dlucredio/cursocompiladores/blob/master/exemplosCodigo/Compiladores.T%C3%B3pico06.An%C3%A1lise%20Sint%C3%A1tica%20Conclus%C3%A3o.roteiro.md#demonstra%C3%A7%C3%A3o-2--analisador-sint%C3%A1tico-preditivo-de-descend%C3%AAncia-recursiva--antlr)
* [Analisador Semântico](https://github.com/dlucredio/cursocompiladores/blob/master/exemplosCodigo/Compiladores.T%C3%B3pico07.An%C3%A1lise%20Sem%C3%A2ntica.roteiro.md#demonstra%C3%A7%C3%A3o-3--analisador-sem%C3%A2ntico-com-verifica%C3%A7%C3%A3o-de-tipos--antlr)
* [Gerador de Código](https://github.com/dlucredio/cursocompiladores/blob/master/exemplosCodigo/Compiladores.T%C3%B3pico08.Gera%C3%A7%C3%A3o%20de%20c%C3%B3digo.roteiro.md#demonstra%C3%A7%C3%A3o-1--gerador-de-c%C3%B3digo-c)

As seguintes classes compõem o projeto:
* `TabelaDeSimbolos` define a tabela de símbolos e as operações associadas;
* `Escopos` adiciona uma pilha de tabelas para permitir a criação de escopos, além de métodos para este gerenciamento;
* `LinguagemSimplesSemanticoUtils` contém métodos auxiliáres para a análise semântica;
* `LinguagemSimplesSemantico` implementa o analisador semântico revisitando a árvore sintática através da classe `BaseVisitor` disponibilizada pelo ANTLR;
* `Java2D` define uma classe auxiliar para desenhar a imagem;
* `LinguagemSimplesGerador` revisita a árvore sintática novamente para gerar a imagem;
* `MeuErrorListener` implementa o tratamento dos erros sintáticos (conforme sugerido no fórum de dúvidas da disciplina).

## Linguagem

O objetivo ao desenvolver a LinguagemSimples, além de exercitar os conhecimentos adquiridos na disciplina, foi criar uma ferramenta que permitisse a criação de imagens simples, através de uma linguagem também bastante simples. Essa era uma vontade que eu tinha quando criança, de automatizar a criação de imagens e padrões.

### Estrutura da linguagem

A LinguagemSimples possue apenas 3 comandos:
* Declarar;
* Atribuir;
* Repetir.

E apenas 3 tipos de variáveis:
* Imagem;
* Cor;
* Número.

### Restrições

* Todo programa escrito na LinguagemSimples deve possuir uma imagem com o nome `Tela`, que representa o desenho final;
* Apenas imagens podem receber atribuições;
* O comando de repetição permite a execução de apenas um comando aninhado.

### Exemplo "Hello World"

	cor 102-178-255 azul
	cor 060-255-060 verde
	cor 255-255-102 amarelo
	
	imagem 100X100 sol
		repetir (n, 1, 100, 1)
			repetir (m, 1, 100, 1)
				sol(nXm) = amarelo
	
	imagem 800X600 Tela
		repetir (n, 1, 800, 1)
			repetir (m, 1, 600, 1)
				Tela(nXm) = azul
	
		repetir (n, 1, 800, 1)
			repetir (m, 300, 600, 1)
				Tela(nXm) = verde
	
		Tela(600X50) = sol

#### Declarar cores

	cor 102-178-255 azul

As cores são declaradas utilizando a palavra-chave `cor`, seguida de 3 números no formato rgb, separados por `-`, seguido por um nome para a cor. Cada número deve estar no intervalo entre 0 e 255.

#### Declarar imagem

	imagem 100X100 sol

As imagens são declaradas utilizando a palavra-chave `imagem`, seguida de 2 números que representam suas dimensões (largura `X` altura), e um nome para a representar.

#### Repetição

		repetir (n, 1, 100, 1)
			repetir (m, 1, 100, 1)

O comando de repetição é formado pela palavra-chave `repetir`, seguida da definição de uma nova variável, seu valor inicial, final, e o quanto ela irá variar a cada iteração.

#### Atribuição

				sol(nXm) = amarelo

O comando de atribuição é composto por duas variáveis, sendo que para a primeria é necessário informar a posição inicial onde ocorrerá a atribuição. Durante essa operação os limites da imagem que receberá a atribuição não devem ser extrapolados.

#### Resultado

A imagem a seguir representa o resultado da execução do programa exemplo "Hello World":

![](https://raw.githubusercontent.com/Igz72/LinguagemSimples/main/exemplos/00-hello_world%20-%20imagem%20gerada.png)