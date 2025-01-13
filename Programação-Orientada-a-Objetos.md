# Programação Orientada a Objetos - Conceitos Fundamentais

Autor: Thomaz da Silva Machado

## 1. Paradigma de Programação

Segundo Deitel & Deitel (2010), um paradigma de programação é uma forma particular de abordar a solução de problemas através da programação. A Programação Orientada a Objetos (POO) é um paradigma baseado no conceito de "objetos", que podem conter dados e código.

> "A orientação a objetos é uma forma de programação que utiliza objetos como seu fundamento. A ideia é aproximar o mundo real do mundo virtual, utilizando técnicas de programação." (BORATTI, 2007)

As principais características que definem o paradigma orientado a objetos são:
- Abstração do mundo real
- Reusabilidade de código
- Modularização
- Manutenibilidade

## 2. Objeto

Conforme Barnes & Kölling (2009), um objeto é uma unidade que combina dados e as operações que podem ser realizadas sobre esses dados. É uma representação de algo do mundo real no programa.

> "Os objetos são unidades de programação que representam componentes do problema a ser resolvido. Em geral, cada objeto é responsável por uma tarefa específica e deve incluir todo o código e os dados necessários para realizar essa tarefa." (ASCENCIO & CAMPOS, 2012)

**Exemplo em Java:**
```java
// Um objeto Carro com estado e comportamento
Carro meuCarro = new Carro("Toyota", "Corolla", 2024);
meuCarro.ligar();
meuCarro.acelerar(60);
```

## 3. Classe

De acordo com Pinheiro (2006), uma classe é um modelo ou template que define as características e comportamentos que seus objetos terão. É a "forma" que gera os objetos.

> "Uma classe é uma estrutura que abstrai um conjunto de objetos com características similares. Uma classe define o comportamento de seus objetos através de métodos e os estados possíveis destes objetos através de atributos." (BORATTI, 2007)

**Exemplo em Java:**

```java
public  class  Carro {
	// Atributos (estado)
	private  String  marca;
	private  String  modelo;
	private  int  ano;
	private  boolean  ligado;
	private  int  velocidade;

	// Construtor
	public  Carro(String  marca, String  modelo, int  ano) {
		this.marca = marca;
		this.modelo = modelo;
		this.ano = ano;
		this.ligado = false;
		this.velocidade = 0;
	}

	// Métodos (comportamento)
	public  void  ligar() {
		this.ligado = true;
	}

	public  void  acelerar(int  velocidade) {
		if (this.ligado) {
			this.velocidade += velocidade;
		}
	}
}
```

## 4. Atributos e Métodos

Sierra & Bates (2007) explicam que atributos são as características ou estados de um objeto, enquanto métodos são as ações ou comportamentos que o objeto pode realizar.

### Atributos

> "Atributos são as características de um objeto. Suas propriedades, também chamados de variáveis de instância." (DEITEL & DEITEL, 2010)

### Métodos

> "Métodos são as ações que um objeto pode realizar. São também chamados de funções ou procedimentos em outras linguagens de programação." (PINHEIRO, 2006)


**Exemplo em Java:**
```java
public  class  Pessoa {
	// Atributos
	private  String  nome; // característica
	private  int  idade; // característica
	private  double  altura; // característica

	// Métodos
	public  void  andar() { // ação
		System.out.println(nome + " está andando");
	}

	public  void  falar(String  texto) { // ação
		System.out.println(nome + " diz: " + texto);
	}
}
```

## 5. Construtores

Segundo Deitel & Deitel (2010), construtores são métodos especiais chamados automaticamente quando um objeto é criado, servindo para inicializar seus atributos.

> "O construtor é um método especial que tem o mesmo nome da classe e é executado automaticamente quando um objeto é instanciado, sendo utilizado para inicializar atributos." (BORATTI, 2007)

**Exemplo em Java:**

```java
public  class  Aluno {
	private  String  nome;
	private  int  matricula;

	// Construtor padrão
	public  Aluno() {
		this.nome = "Sem nome";
		this.matricula = 0;
	}

	// Construtor com parâmetros
	public  Aluno(String  nome, int  matricula) {
		this.nome = nome;
		this.matricula = matricula;
	}
}
```

  

## 6. Mensagens entre Objetos

Barnes & Kölling (2009) explicam que objetos se comunicam através de mensagens, que são basicamente chamadas de métodos entre objetos.

> "A comunicação entre objetos é feita através de mensagens. Uma mensagem é uma solicitação para que um objeto execute um de seus métodos." (ASCENCIO & CAMPOS, 2012)

**Exemplo em Java:**

```java
public  class  Sistema {
	public  static  void  main(String[] args) {
	// Criando objetos
	ContaBancaria  conta = new  ContaBancaria(1000.0);
	Cliente  cliente = new  Cliente("João");
	// Mensagem do cliente para a conta
	cliente.realizarSaque(conta, 500.0);
	}
}

public  class  Cliente {
	private  String  nome;
	
	public  Cliente(String  nome) {
		this.nome = nome;
	}

	// Método que envia mensagem para outro objeto
	public  void  realizarSaque(ContaBancaria  conta, double  valor) {
		conta.sacar(valor); // Mensagem enviada para o objeto conta
	}
}

  

public  class  ContaBancaria {
	private  double  saldo;
	
	public  ContaBancaria(double  saldoInicial) {
		this.saldo = saldoInicial;
	}

	// Método que recebe mensagem
	public  void  sacar(double  valor) {
		if (valor <= saldo) {
			saldo -= valor;
		}
	}
}
```

## Referências

DEITEL, Harvey M.; DEITEL, Paul J. Java, como programar. 8. Pearson Education do Brasil. 2010

BORATTI, Isaias Camilo. Programação orientada a objetos em java. 1. Visual Books. 2007

BARNES, David J.; KÖLLING, Michael. Programação orientada a objetos com java: uma introdução prática usando o BlueJ. 4. Pearson Prentice Hall. 2009

SIERRA, K.; BATES, B. USE A CABEÇA! JAVA. 2. 1. ALTA BOOKS. 2007

PINHEIRO, Francisco A. C. Fundamentos de computação e orientação a objetos usando Java. 1. LTC Livros Técnicos e Científicos. 2006

ASCENCIO, Ana Fernanda Gomes; CAMPOS, Edilene Aparecida Veneruchi de. Fundamentos da programação de computadores: algoritmos, Pascal, C/C++ (padrão ANSI) e Java. 3. Pearson Education do Brasil. 2012