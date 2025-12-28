```python
# Sistema de Lista de Compras

def exibir_menu():
    print("\n=== Menu de Compras ===")
    print("1. Adicionar item")
    print("2. Ver lista de compras")
    print("3. Remover item")
    print("4. Sair")

def adicionar_item(lista):
    item = input("Digite o nome do item: ")
    quantidade = input("Digite a quantidade: ")
    lista.append({"item": item, "quantidade": quantidade})
    print(f"{item} adicionado à lista.")

def ver_lista(lista):
    if not lista:
        print("A lista de compras está vazia.")
    else:
        print("\nLista de Compras:")
        for i, produto in enumerate(lista, start=1):
            print(f"{i}. {produto['item']} - Quantidade: {produto['quantidade']}")

def remover_item(lista):
    ver_lista(lista)
    
    if lista:  # Verifica se a lista não está vazia
        try:
            indice = int(input("Digite o número do item que deseja remover: ")) - 1
            if 0 <= indice < len(lista):
                item_removido = lista.pop(indice)
                print(f"{item_removido['item']} removido da lista.")
            else:
                print("Índice inválido.")
        except ValueError:
            print("Por favor, insira um número válido.")

def main():
    lista_de_compras = []
    
    while True:
        exibir_menu()
        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            adicionar_item(lista_de_compras)
        elif opcao == "2":
            ver_lista(lista_de_compras)
        elif opcao == "3":
            remover_item(lista_de_compras)
        elif opcao == "4":
            print("Saindo do sistema. Até logo!")
            break
        else:
            print("Opção inválida. Tente novamente.")

if __name__ == "__main__":
    main()
```

