**DISPLAY**
  tempo corrido (do dia)
  tempo aproveitado (em que esta trabalhando)
  tempo restante (do dia)
  tempo restante (da tarefa se atual)
  tempo corrido da tarefa (se corrente)

**FUNCTIONALITIES**
  TIME COUNTER
    * Time Counter
      elapsed and regressive task time counter
    * SubCounter define sub counter for a small sub-task to limit time you work on then
    * é possível identificar o tempo em que você perde com uma funcionalidade porque precisa de treinamento?
  SEARCH
    * by task number
    * by date range
  REPORT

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
