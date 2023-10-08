Welcome to the Pedra-Papel-Tesoura wiki!
from random import randint

t = ["Pedra", "Papel", "Tesoura"]

nome = input("Digite seu nome:")
print("Digite 'resetar' para resetar a pontuação")

Voce = 0
PC = 0

mensagem = ""

def ganhou():
  global Voce
  Voce+=1
  print (mensagem)
  print('Computador =', PC, '\n', nome, '=', Voce)

def perdeu():
  global PC
  PC+=1
  print (mensagem)
  print('Computador =', PC, '\n', nome, '=', Voce)

while True:
  computador = t[randint (0,2)]
  jogador = input("Pedra, Papel, Tesoura?(ped, pap, tes)")
  if jogador == computador:
        print("Empate!")
        print('Computador =',PC)
        print(nome,'=',Voce)
  elif jogador == "ped":
        if computador == "pap":
            mensagem = "Você perdeu!, Papel cobre Pedra"
            perdeu()
        else:
            mensagem ="Você ganhou! Pedra destrói Tesoura"
            ganhou()
  elif jogador == "pap":
        if computador == "tes":
            mensagem = "Você perdeu!, Tesoura corta Papel"
            perdeu()
        else:
            mensagem ="Você ganhou!, Papel cobre Pedra"
            ganhou()
  elif jogador == "tes":
        if computador == "ped":
            mensagem = "Você perdeu!, Pedra destrói Tesoura"
            perdeu()
        else:
            mensagem ="Você ganhou!, Tesoura corta Papel"
            ganhou()
  elif jogador == "resetar":
      Voce=1*0
      PC=1*0
      print("A pontuação foi resetada!")
else:
    print("Essa jogada foi inválida. Selecione uma opção válida!")