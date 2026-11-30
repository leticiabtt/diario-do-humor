# diario-do-humor
Programa em Python que registra o humor durante sete dias e exibe um resumo semanal. 
# 🌸 Diário do Humor 🌸

print("=" * 40)
print("       🌸 DIÁRIO DO HUMOR 🌸")
print("=" * 40)

nome = input("\nQual é o seu nome? ")

humores = []

for dia in range(1, 8):

    print(f"\n📅 DIA {dia}")
    print("-" * 30)

    print("Como você está se sentindo?")
    print("1 - 😊 Feliz")
    print("2 - 😐 Normal")
    print("3 - 😢 Triste")
    print("4 - 😡 Irritado")
    print("5 - 😴 Cansado")

    opcao = input("\nEscolha uma opção (1-5): ")

    if opcao == "1":
        humor = "Feliz 😊"

    elif opcao == "2":
        humor = "Normal 😐"

    elif opcao == "3":
        humor = "Triste 😢"

    elif opcao == "4":
        humor = "Irritado 😡"

    elif opcao == "5":
        humor = "Cansado 😴"

    else:
        humor = "Não identificado"

    humores.append(humor)

print("\n" + "=" * 40)
print(f"💗 RESUMO DA SEMANA DE {nome.upper()}")
print("=" * 40)

for dia, humor in enumerate(humores, start=1):
    print(f"Dia {dia}: {humor}")

print("\n🌷 Obrigada por usar o Diário do Humor!")
