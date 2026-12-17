# Checkpoints em pipelines de dados: como validar uma retomada

Quando uma coleta longa cai perto do fim, reiniciar do zero custa tempo e pode devolver uma fotografia diferente da fonte. No [Pipeline de Dados Territoriais](https://github.com/beehgiovani/pipeline-dados-territoriais), usei SQLite para registrar checkpoints e retomar o processamento. O recorte público de Mogi das Cruzes, referente a 2024, reuniu 233.377 registros.

### O que eu verificaria primeiro

Eu interromperia uma execução de teste logo depois de persistir um lote e antes de avançar para o próximo. Depois de retomar, compararia a contagem, os identificadores únicos e uma amostra de valores com uma execução completa da **mesma versão da entrada**. Se a contagem bater, mas um identificador apareceu duas vezes e outro sumiu, a retomada ainda tem um problema.

### O limite que vale deixar visível

Um registro pode ter referência por centro de quadra ou logradouro, sem coordenadas exatas do lote. Quem está conferindo no mapa precisa conseguir distinguir essas situações. Documentar a origem e a precisão da referência evita que um ponto aproximado seja usado como se fosse o contorno oficial do imóvel.
