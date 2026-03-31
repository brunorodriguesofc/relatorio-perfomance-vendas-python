#Relatório de Performance de Vendas

#esse codigo avalia:

#faturamento por produto
#imposto total
#crescimento mensal
#classificação de desempenho


# E Gera um relatório final consolidado, com:

#total vendido
#total de imposto
#crescimento mês a mês
#classificação da loja


#🔹 Dados iniciais

dic_produtos = {"notebook": 3000, "mouse": 100, "teclado":200, "monitor": 1500}


vendas_2023 = {"Jan": 10000, "Fev": 12000, "Mar": 8000}
vendas_2024 = {"Jan": 12000, "Fev": 15000, "Mar": 10000}

#🔹 Parte 1 — Faturamento e imposto
#Regras:
#até 1000 → 10%
#acima de 1000 → 15%


#calcular imposto de cada produto
#somar faturamento total
#somar imposto total

faturamento_total = 0
imposto_total = 0

for preco in dic_produtos.values():
    faturamento_total += preco
    
    if preco > 1000:
        taxa = 0.15
    else:
        taxa = 0.10
        
    imposto_total += preco * taxa


#🔹 Parte 2 — Crescimento mensal

#Para cada mês:
#crescimento = vendas_2024 / vendas_2023 - 1

#Mostre:
#Jan: 20.0%
#Fev: 25.0%
#Mar: 25.0%

crescimentos = {}
total_crescimento = 0
for mes in vendas_2024:
    crescimento = vendas_2024[mes] / vendas_2023[mes] - 1
    crescimentos[mes] = crescimento
    total_crescimento += crescimento
        

#🔹 Parte 3 — Média de crescimento

#Calcule:
#media_crescimento = soma dos crescimentos / quantidade de meses


media_crescimento = total_crescimento / len(vendas_2024)



#🔹 Parte 4 — Classificação da loja

#Regra:
#≥ 20% → Alta performance
#≥ 10% → Média performance
#< 10% → Baixa performance

if media_crescimento >= 0.20:
    classificacao = "Alta performance"
elif media_crescimento>= 0.10:
    classificacao = "Média Performance"
else:
    classificacao = "Baixa Performance"



#🔹 Parte 5 — Saída final 

#Mostra exatamente assim:

#RELATÓRIO DA LOJA

#Faturamento total: R$X.XXX,XX
#Total de imposto: R$X.XXX,XX

#Crescimento por mês:
#Jan: XX.X%
#Fev: XX.X%
#Mar: XX.X%

#Média de crescimento: XX.X%

#Classificação: Alta performance

print()
print("RELATÓRIO DA LOJA")
print()
print(f"Faturamento total: R${faturamento_total:,.2f}")
print(f"Total de imposto: R${imposto_total:,.2f}")
print()
print(f"Crescimento por mês:")
for mes in crescimentos:
    print(f"{mes}: {crescimentos[mes]:.1%}")
print()
print(f"Média de crescimento: {media_crescimento:.1%}")
print()
print(f"Classificação: {classificacao}")
