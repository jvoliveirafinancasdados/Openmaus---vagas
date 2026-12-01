---
name: busca-indeed-brasil
description: Busca oportunidades de Dados, BI e Negócios no Indeed Brasil para o Radar.
---

Use o app Indeed Job Search diretamente. Alterne 2–3 termos como analista de dados, data analyst e analytics engineer, sempre com country_code=BR, location=Brazil e remote_only=true. Até 10 resultados por chamada, sem paginação neste fluxo. Registre cobertura parcial e falha de fonte quando aplicável.

Deduplique pelo job_key quando fornecido. Na chamada direta, use jrtk como identificador da amostra quando job_key estiver ausente. Cruze com o tracker e com amostras Gupy/Joonow disponíveis por empresa, título normalizado e ID oficial. Preserve anúncios distintos por senioridade. Confirme abertura, modalidade, elegibilidade, prazo e remuneração no portal oficial. Priorize vagas recentes. Acima de 90 dias, só considere se a abertura for confirmada. Trate remuneração não declarada como desconhecida.

Alternativa via shell: pacote radar-indeed-codex entregue por Integrações em 01/12/2026. Use diretório novo. Confirme login ChatGPT e passe apenas termos ao coletar_indeed.sh. O argumento --comparar fica na chamada separada ao parse_indeed.py. Só use os arquivos de saída se o comando confirmar sucesso. Se falhar, reporte erro real em vez de zero vagas. A busca pelo app dispensa credencial do HasData.

Origem: pacote de Integrações de Vagas e teste direto do Radar em 01/12/2026.