import os

resposta = os.system("ping google.com")

if resposta == 0:
    print("Internet funcionando")
else:
    print("Sem conexão")
