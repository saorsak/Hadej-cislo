import random

# počítač vygeneruje číslo
tajne_cislo = random.randint(1, 100)

pokusy = 0
uhodnuto = False

print("🎮 Hádej číslo od 1 do 100")

while uhodnuto == False:
    tip = int(input("Zadej svůj tip: "))
    pokusy += 1

    if tip < tajne_cislo:
        print("⬆️ Dej větší číslo!")
    elif tip > tajne_cislo:
        print("⬇️ Dej menší číslo!")
    else:
        print("🎉 Správně!")
        print("Počet pokusů:", pokusy)
        uhodnuto = True
