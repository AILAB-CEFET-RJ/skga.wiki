# Instalando o pacote que você acabou de fazer upload
-------------------------------------------------

Você pode usar o `pip` para instalar seu pacote e verificar se ele funciona.
Crie um `ambiente virtual` e instale seu pacote a partir do TestPyPI:

```bash
python3 -m pip install --index-url https://test.pypi.org/simple/ --no-deps skga-by-MLRG==0.0.1
```

Certifique-se de especificar seu nome de usuário no nome do pacote!

O pip deve instalar o pacote do TestPyPI e a saída deve ser algo parecido com isto:

```
Collecting skga-by-MLRG
   Downloading https://test-files.pythonhosted.org/packages/.../skga-by-MLRG-0.0.1-py3-none-any.whl
Installing collected packages: skga-by-MLRG
    Successfully installed skga-by-MLRG-0.0.1
```

   Este exemplo usa a opção ``--index-url`` para especificar o TestPyPI em vez de
   PyPI ao vivo. Além disso, ele especifica ``--no-deps``. Como o TestPyPI não tem
   os mesmos pacotes do PyPI ao vivo, é possível que a tentativa de
   instalar dependências possa falhar ou instalar algo inesperado. Embora nosso
   pacote de exemplo não tenha dependências, é uma boa prática evitar
   a instalação de dependências ao usar o TestPyPI.

Você pode testar se ele foi instalado corretamente importando o pacote.
Certifique-se de ainda estar em seu ambiente virtual e execute o Python:

`py/python3`

e importe o pacote:

```python
>>> from skga-by-MLRG import HyperBRKGASearchCV
```