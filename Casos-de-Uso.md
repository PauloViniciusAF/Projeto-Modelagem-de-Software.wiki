# Diagrama 
![Casos de Uso](https://uml.planttext.com/plantuml/png/pLVDRjj64BxpAHRAeSeXXlYZ7nU14KeYZG9nqrfnW1O4YXKvaHScTvKbAIKf3FGX-W913q4BvDH7u9lqIJfBSaLITEeqA8h0EenslldTRsRb9sb6PPOdCRbWeHI9MBEOHJI2dwxacd9g6EaDurigQKBMDBpPI97pQ25Y8Sa3trL_BKIUGaXJ83yRXCoFqPxds_vSQOICGDQdzdoodFjuwaefzlMXjN3yKnSFVS6p5NiBnBJgRz_I113BQ6pSjYBJC4F3E-Ck9zxCzu_ZMeknxyxk2r6hipSnaBM8eqxCBKQYcuzKwpl-r5yUHvsF5exNZMh_owXSP1yBwVjpRt8SSkdCPwDH9wJPSLWs_lar2syuf2anJ-oMChscaTWplY4lQPo2ONn5_lhrb-f3NEmvfCt1b_0nAYOChjAyU2UP2FZGDHyE24s9Qsgb6oMCipIJM9nK2Aj6M1hXlShP5aW4v3Ad2c7N25iZpca6U_e68G7_ZcxmzdWcoD1rQg137Znbc-li1uXZiTTMFfF9dahqZ9czWE93cCVAQbnRZRjMdNQlC6D8w1VKRqD2c56-GPuET7ROidD8i-8teSIZhKAghJ900YCZzG0Dt12P9mYG1OqeNeiOb0mdXuKok5gCp81V0etPMoh9Kx5XlEoOKlIWLi1hJuZLJD1mgmUV1dmbOXOot8La2Mc8auBNuuOqAlv8M7WmdQBfRIVpAqmx4aJVv5rvsvYCu6aUA-yQc0PyoTAjuCM77R1K1x1xrewgEWMvQnbhjDD3Zz4jfEjOlCgXPH3m7QFa-qko415ewt7FUX9mZuSWLTTUCAml8KXkxoLaEPuSIAuTJ7eEPYhP4DOWoK8MlqSC9sAh9cm9En7dnNl52lJguQjJVWauSiB5pc3R4yeZgdtFUfrkaSgN8gDtjVgqVUzDyPngayhvwR6XEGhuXU2OhZ8iiG77F9z3iXL4iQusDKSzKwJbEKZW8KFJ7mL7d5e9giIGuTTgBu2QzbY4vHHePptYcaxf31rTGaopua-aBJBbsHRFIcS7ffXEhq4NbESPyBh9P0MRN5ByUbUdJ4i7UePFHL9cl4AIiUAz86wUYQHubx5GTypipOo9hFPUGvXdsaTvbTg7jklnsKI6kbkSDJN4B64PbB6RtYY-b6tKBiPLeRVTNQZwqxHNxNOor8F-y3_Ra0QwVVJeh5eoZMorPBibEorvt98dBNdQacVtr6JXmz1-gJwtC0CzDMKSvDD6HbutSWk3D6lmK_8rUVnuHzKgFpkx9tUR33jlwEVdRhTorp8Iwv_3EsJOFD3Dwlg4B0nrOMKOrxado9WCM-_vOU5yMgagphYACsx5LB9vEE_4_uQ7SHxX3ouWtckSzEX__EcbCdJ8oKd5-P88h4e7cL1MKkkSKWTbVfLgebMpdafROS57AdEaLLPFPMdLSHx64yJW_pB6tm00)

# Atores

 > A1 - Usuário

 > A2 - Administrador

 > A3 - Equipe de Rua

 > A4 - Gateway de Pagamento

 > A5 - Firmware do Veículo

# Casos de Uso 

## UC00 --- Realizar Login

**ID:** UC00\
**Ator(es):** A1 — Usuário, A2 — Administrador, A3 — Equipe de Rua \
**Pré-condição:** O usuário possui cadastro ativo no sistema. \
**Pós-condição:** O usuário é autenticado e direcionado à área correspondente ao seu perfil.

### Fluxo Principal

1. O usuário acessa a tela de login do sistema.
2. O sistema solicita as credenciais de acesso (e-mail e senha).
3. O usuário informa o e-mail e a senha.
4. O sistema valida as credenciais informadas.
5. O sistema identifica o perfil do usuário (usuário, administrador ou equipe de rua).
6. O sistema autentica o usuário e redireciona para a tela inicial correspondente ao perfil.

### Fluxos Alternativos

**FA1 — Credenciais inválidas**

1. No passo 4, o sistema identifica que o e-mail ou a senha estão incorretos. 
2. O sistema exibe "E-mail ou senha inválidos" e incrementa o contador de tentativas. 
3. O fluxo retorna ao passo 2 do fluxo principal.

**FA2 — Conta bloqueada por excesso de tentativas**

1. No passo 4, o número máximo de tentativas falhas (5) é atingido. 
2. O sistema bloqueia temporariamente a conta e exibe "Conta bloqueada — tente em 30 minutos". 
3. O caso de uso é encerrado.

**FA3 — Recuperação de senha**

1. O usuário seleciona "Esqueci minha senha". 
2. O sistema solicita e valida o e-mail cadastrado. 
3. O sistema envia link de redefinição e exibe confirmação. 
4. O caso de uso é encerrado.
