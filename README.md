def tiene_longitud_valida(password):
    return len(password) >= 8


def tiene_mayuscula(password):
    for caracter in password:
        if caracter.isupper():
            return True
    return False


def tiene_digito(password):
    for caracter in password:
        if caracter.isdigit():
            return True
    return False


def tiene_caracter_especial(password):
    caracteres_especiales = "!@#$%"
    for caracter in password:
        if caracter in caracteres_especiales:
            return True
    return False


def no_tiene_tres_iguales_seguidos(password):
    for i in range(len(password) - 2):
        if password[i] == password[i+1] == password[i+2]:
            return False
    return True
def validar_password(password):
    return (
        tiene_longitud_valida(password) and
        tiene_mayuscula(password) and
        tiene_digito(password) and
        tiene_caracter_especial(password) and
        no_tiene_tres_iguales_seguidos(password)
    )
def diagnosticar_password(password):
    es_valida = True

    if not tiene_longitud_valida(password):
        print("❌ Debe tener al menos 8 caracteres.")
        es_valida = False

    if not tiene_mayuscula(password):
        print("❌ Debe contener al menos una letra mayúscula.")
        es_valida = False

    if not tiene_digito(password):
        print("❌ Debe contener al menos un dígito.")
        es_valida = False

    if not tiene_caracter_especial(password):
        print("❌ Debe contener al menos un carácter especial (!, @, #, $, %).")
        es_valida = False

    if not no_tiene_tres_iguales_seguidos(password):
        print("❌ No debe contener tres caracteres iguales seguidos.")
        es_valida = False

    if es_valida:
        print("✅ La contraseña es válida.")

    return es_valida
password = "Dani2008@"

print(validar_password(password))  # True o False
diagnosticar_password(password)
