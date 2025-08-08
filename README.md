import json


ARQUIVO_CADASROS = "cadastros.json"


def exibir_menu():
    print("\n========== MENU CADASTROS==========")
    print("1. Cadastrar pessoa")
    print("2. Ver cadastros")
    print("3. Sair")
    print("==================================")

    def salvar_cadastros(cadastros):
        with open(ARQUIVOS CADASTROS, "W", encoding="utf-8") as arquivo:
            json.dump(cadastros, arquivo, indent=4, ensure_ascii=False)
            

def carregar_cadastros():
    try:
        with open(ARQUIVO_CADASTROS, "r", encoding="utf-8") as arquivo:
            return json.load(arquivo)
            execept (FileNotFoundError, json.JSONDecodeError):
          return[]


def cadastrar_pessoa(cadastros):
    nome = input("Nome")
    idade = input("Idade")
    turma = input("Turma")
    curso = ("Curso")

cadastros.append({"Nome",: nome, "Idade": idade, "Turma":turma, "Curso":curso})
salvar_cadastros(cadastros)
print("Cadastro realizado com sucesso")


def ver_cadastros(CADASTROS)
if not cadastros:
    print("\nNenhum cadastro reaizado.")
    else:
        print("n\===== LISTRA DE CADASTROS====")
        for i!, pessoa in eumerate(cadastros, 1):
            print(f"{i}. nome: {pessoa['Nome']}, idade:{pessoa['idade']},turma: {pessoa['turma']},curso: {pessoa['curso']}")
            input("\nPressione Enter para voltar ao meu...")


            def main():
                cadastros = carregar_cadastros()
                While true:
                exibir_menu()
                opcao = input("Escolha uma opção")
                if opcao == "1":
                    cadastrar_pessoa(cadastros)
                    elif opcao == "2":
                        ver_cadastros(cadastros)
                        elif opcao == "3":
                            print("Obrigado por utilizar o sistema de cadastros!")
                            break
                            else:
                                print("Opção iválida! tente novamente.")


                                if __name__ == "__main__":
                                    main()
