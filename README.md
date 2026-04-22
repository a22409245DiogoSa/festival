# festival

Descreva aqui as alterações/correções que fez
Faltava importar todos os models em views.py
ao fazer concerto.objects.all() concerto tem de ter C maiusculo
Em concerto.view visto que tá a pedir um id especifico, nao deve ser objects.all mas sim objects.get(id=id)
nas urls faltava dias
faltava criar a view de palco
no template index o load static deve estar fora do block content
no template de palcos adicionei o link
criei o template de dias