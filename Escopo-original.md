## Entidades
- [Carro](#carro)
- [Motocicleta](#motocicleta)
- [Loja](#loja)

### Carro
* **chassi**: String
* **montadora**: String
* **modelo**: String
* **tipo**: String
* **cor**: String
* **motorizacao**: Float
* **cambio**: String
* **preco**: Float

### Métodos
* adicionarCarro();
* pesquisarCarro();
* buscarCarro(String chassi);

### Entidade Motocicleta
* **chassi**: String
* **montadora**: String
* **modelo**: String
* **tipo**: String
* **cor**: String
* **cilindrada**: Float
* **capacidadeTanque**: String
* **preco**: Float

### Métodos
* adicionarMoto();
* pesquisarMoto();
* buscarMoto(String chassi);

### Entidade Loja
* **endereco**: String
* **nome**: String
* **estoqueCarros**: Carro[]
* **estoqueMotocicleta**: Motocicleta[]

### Métodos
* listarEstoqueDeCarros();
* listarEstoqueDeMotos();