# Aulas-py
Comandos basicos

# Multiplique um número por 3 e subtraia 9. O resultado é igual ao próprionúmero.” Qual é esse número?

p = float(input("digite um numero: "))

f = p
x = f * 3 
x = x - 9

if x == p:
    print(f"vc digitou o numero certo {p}" )
else:
    print("voce errou")


# exercício 1

print("digite um numero que a soma dela mais o dobro da 36")

x = int(input("digite"))


if  36 == x * 2 + x:
    print("Vc acertou!!!")
else:
    print("vc errou")
