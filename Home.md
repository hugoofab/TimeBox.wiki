**DISPLAY**
  tempo corrido (do dia)
  tempo aproveitado (em que esta trabalhando)
  tempo restante (do dia)
  tempo restante (da tarefa se atual)
  tempo corrido da tarefa (se corrente)

**FUNCTIONALITIES**

  **TIME COUNTER**
  * Time Counter
    elapsed and regressive task time counter
  * SubCounter define sub counter for a small sub-task to limit time you work on then
  * é possível identificar o tempo em que você perde com uma funcionalidade porque precisa de treinamento?
  * pedir pausa - voltar à tarefa. isso vai definir uma pausa extraordinária e será contabilizado no relatório (deve iniciar um cronometro que irá exibir tempo incremental até que seja solicitado o retorno
  
  **SEARCH**
  * by task number
  * by date range
  
  **REPORT**

**BUSINESS RULES**
  * When you finish a long task you should stop for minutes
  * When you are focused in a late task without stop last x minutes you should stop for a while to refresh mind and maybe re think things
  * Device can (if it was set to) eventually notice user to make sure He's focused in his work, se o usuário demorar 30s pra responder, o tempo da tarefa é pausado
  * no inicio do dia, o usuário poderá opcionalmente dizer que horas foi dormir ontem e que horas acordou hoje, apenas para fins de estatísticas.
  * você pode agendar várias tarefas onde você irá estimar o tempo de cada e o sistema será flexível caso você precise de mais tempo
  * uma tarefa não irá iniciar automáticamente após a outra sem a intervenção do usuário (o tempo estimado inicialmente e o tempo total será registrado para relatório estatístico e ajudar nas próximas estimativas)
  * o registro de várias tarefas deve ser muito prático, e pode ser feito através de interface web para poder digitar de uma forma simples
  * deve ser possível conectar pelo celular via wifi ao sistema para entrar os dados das tarefas, caso não possa conectar o TimeBox na rede corporativa

**HUMAN MAN INTERFACE**

  **BUTTONS**

  **Reset**
  * in active timer: cancel active timer
  * in active task: cancel active task and go to a new task
  * other: go to home screen
  * in option setting: go to home screen without save
  
  **Back**
  * in active timer: back to active task
  * in active task: back to home screen
  * in settings screen: back to prior screen up to reach home screen
  * in option setting: step left erasing data

  **Start**
  * home screen: new task?
  * pause task: continue task
  * active task but no active timer: start default timer
  * out of active timer screen but with active timer running: go to active timer screen
  * in settings screen: enter

  **increase time**
  * in active timer: increase by +5
  * in settings screen: go to next option
  * in option setting: change setting by +1 if number, increase letter if string

  **decrease time**
  * in active timer: decrease by -5
  * in settings screen: back to prior option
  * in option setting: change setting by -1 if number, decrease letter if string
        



**DATA MODEL**
(we'll save just task numbers, no name for while)

work_day (
  * initial_hour
  * final_hour
  * week_days
)

task (
  * task_number       (unique, pk, not auto_increment, will be defined by user)
  * date_time_creation
  * estimated_hours
  * work_hours_total
  * data finalizacao
  * foi trabalhado após finalização? S/N
)

time_worked (
  * id_time_work
  * task_number
  * ini_time
  * end_time
  * date
)

task_status(
  * id_status
  * ds_status
)

insert into task_status ( ds_status ) values 
( "Created" ),
( "Delivered" ),

task_status_history (
  * id_task
  * datetime
  * id_status
)
