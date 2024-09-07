class maquinapulirpiedra:
    def __init__(self, piedra, pulido):
        self.piedra = piedra
        self.pulido = pulido
        self.comenzado = False

    def comenzar(self):
        self.comenzado = True
        print(f"El {self.piedra} {self.pulido} comenzó a pulirse")

    def terminar(self):
        self.comenzado = False
        print(f"El {self.piedra} {self.pulido} terminó de pulirse")
