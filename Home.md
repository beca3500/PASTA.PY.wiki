lista_compras = ["bala","doritos","chiclete","bolacha","refrigerante"]

def mostrar_lista():
    print("\n📝 Lista de Compras:")
    if lista_compras:
        for i, item in enumerate(lista_compras, start=1):
            print(f"{i}. {item}")
    else:
        print("A lista está vazia.")

while True:
    print("\nEscolha uma opção:")
    print("1 - Adicionar item à lista")
    print("2 - Atualizar um item")
    print("3 - Remover um item")
    print("4 - Limpar a lista")
    print("5 - Sair")

    opcao = input("Digite o número da opção desejada: ")

    if opcao == "1":
        item = input("Digite o item que deseja adicionar: ")
        lista_compras.append(item)
        print(f"'{item}' foi adicionado à lista.")

    elif opcao == "2":
        mostrar_lista()
        antigo = input("Digite o nome do item que deseja atualizar: ")
        if antigo in lista_compras:
            novo = input("Digite o novo nome do item: ")
            index = lista_compras.index(antigo)
            lista_compras[index] = novo
            print(f"'{antigo}' foi atualizado para '{novo}'.")
        else:
            print(f"'{antigo}' não está na lista.")

    elif opcao == "3":
        mostrar_lista()
        remover = input("Digite o nome do item que deseja remover: ")
        if remover in lista_compras:
            lista_compras.remove(remover)
            print(f"'{remover}' foi removido da lista.")
        else:
            print(f"'{remover}' não está na lista.")

    elif opcao == "4":
        lista_compras.clear()
        print("A lista foi completamente limpa!")

    elif opcao == "5":
        print("Saindo do sistema... Boas compras, meu docinho! 💕🛒")
        break

    else:
        print("Opção inválida. Tente novamente.")

    mostrar_lista()
