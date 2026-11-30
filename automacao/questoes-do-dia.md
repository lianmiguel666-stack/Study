# Questões do dia

Uma tarefa agendada no Claude roda **todo dia às 7h12 (horário de Brasília)** até 13/12/2026. Cada execução:

1. Cria 6 questões inéditas no estilo FAFIPA (1 Português, 1 Raciocínio Lógico, 1 Informática, 1 Legislação, 2 Conhecimentos Específicos).
2. Grava a rodada no banco do app, coleção `diarias`, documento `AAAA-MM-DD`, no formato:

```json
{"data":"2026-12-01","cargo":"AA","questoes":[
  {"a":"pt","t":"tópico","s":"enunciado","o":["A","B","C","D","E"],"r":2,"e":"explicação","why":["...","...","...","...","..."]}
]}
```

   `a` é a área (`pt`, `rl`, `inf`, `leg`, `esp`) e `r` é o índice (0 a 4) da alternativa correta.
3. Se o Gmail estiver conectado ao Claude, envia as questões por e-mail para a própria conta, com o gabarito comentado no final.
