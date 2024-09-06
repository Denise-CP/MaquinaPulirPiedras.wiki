import unittest

class TestMaquinaPulirPiedras(unittest.TestCase):

    def setUp(self):
        self.maquina = MaquinaPulirPiedras()

    def test_prender(self):
        self.maquina.prender()
        self.assertTrue(self.maquina.prendida)

    def test_apagar(self):
        self.maquina.prender()
        self.maquina.apagar()
        self.assertFalse(self.maquina.prendida)

    def test_pulir_piedra(self):
        self.maquina.prender()
        resultado = self.maquina.pulir_piedra("granito")
        self.assertEqual(resultado, "Piedra de granito pulida al nivel 3.")
        self.assertEqual(self.maquina.piedras_pulidas, 1)

    def test_pulir_sin_prender(self):
        with self.assertRaises(Exception):
            self.maquina.pulir_piedra("granito")

    def test_tipo_piedra_invalido(self):
        self.maquina.prender()
        with self.assertRaises(ValueError):
            self.maquina.pulir_piedra("diamante")

if __name__ == "__main__":
    unittest.main()
