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

# exercício Funções

Parte 1
def valida_stringa(str,mini,max):
    n = len(str)    
    result = n <= max
    result2 = n >= mini
    if result and result2:
        print("Está dentro dos conformes")
    else:
        print("nao está no conforme")
    return  

a = input("Fale uma palavra: ")
b = int(input("fale um valor minimo da string: "))
c = int(input("fale um valor maximo da sting: "))
valida_stringa(a,b,c)

Parte 2

def soma_imposto(taxa_imposto, custo):
    return custo + (custo * (taxa_imposto / 100))

custo = float(input("Digite o custo do item: "))
taxa = float(input("Digite a taxa de imposto (%): "))

resultado = soma_imposto(taxa, custo)

print(f"O valor final é: R$ {resultado:.2f}")
