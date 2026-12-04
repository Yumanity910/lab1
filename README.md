Выполнил: Резунов Александр ИЭ-25

<div align="center">
  
  # 1. Установка виртуальной машины:
  <p> o	Создал новую виртуальную машину, выделив для нее 2 ГБ ОЗУ и 30 ГБ жесткого диска. </p>
  <img width="734" height="517" alt="1" src="https://github.com/user-attachments/assets/5b570fef-3ae7-4e39-9fe9-d99578cfd7a7" />

  
  # 2. Установка Debian:
  <p> o	Скачал ISO-образ Debian и установил его на виртуальную машину. </p>
  <p> o	Настроил основные параметры </p>
  <img width="518" height="391" alt="2" src="https://github.com/user-attachments/assets/bbcfcd96-5d66-4d3d-81d1-36dc6f0af655" />

  
  # 3.	Обновление системы:
  <p> o	Настроил подключение к интернету через NAT и Bridged. </p>
  <img width="467" height="224" alt="5" src="https://github.com/user-attachments/assets/fcf35018-79a6-4e4c-b056-8ef6f34664d0" />
  <img width="466" height="208" alt="6" src="https://github.com/user-attachments/assets/8217ecb7-35c7-48ca-bded-5140bd453d98" />

  
  <p> o	Выполнил обновление системы, используя sudo apt-get update и sudo apt-get upgrade. </p>
  <img width="371" height="79" alt="3" src="https://github.com/user-attachments/assets/498a624f-7e3f-41c1-9578-dbc9485769d9" />
  <img width="428" height="118" alt="4" src="https://github.com/user-attachments/assets/05b35cc6-13bc-455b-836b-40e959c474b9" />

  
  # 4. Настройка SSH:
  <p> o	Установил и настроил SSH-сервер. </p>
  <p>Установка SSH пакетов (-y : Согласие на все вопросы)</p>
  <img width="370" height="132" alt="7" src="https://github.com/user-attachments/assets/e0156a30-f268-4c9b-9c0d-3f67844567de" />
  <p>Установил службу SSH в авто-загрузку</p>
  <p> (--now : включить службу сейчас без перезагрузки) </p>
  <p> (systemctl enable : авто-загрузка служб)</p>
  <img width="371" height="246" alt="8" src="https://github.com/user-attachments/assets/298a2d29-2c66-4a42-940f-8c0477f4204f" />
  <p> o Подключился по SSH с основного ПК к ВМ </p>
  <p>По паролю:</p>
  <img width="565" height="379" alt="9" src="https://github.com/user-attachments/assets/7917387d-2669-4de3-9584-3eb0aaff170e" />
  <p>По ключу:</p>
  <p>Создал ключ SSH по типу шифрования : ed25519</p>
  <img width="457" height="318" alt="10" src="https://github.com/user-attachments/assets/343e8e8e-93ce-405e-9687-99c95e18f254" />
  <p>Создал директорию .ssh для ключа (проверил что дир. создалась корректно)</p>
  <img width="156" height="37" alt="11" src="https://github.com/user-attachments/assets/79307462-d8c2-423f-9fea-e7b8cf0a84f2" />
  <p>В файл с ключом, записал ключ-pub (замок) из хоста (который создал пару шагов назад)</p>
  <p>Установил права доступа к .ssh директории и файлу с ключом-pub (для корректной работы)</p>
  <img width="371" height="46" alt="13" src="https://github.com/user-attachments/assets/51eacbde-1b52-4924-85e4-e87e2868f2f2" />
  <img width="845" height="306" alt="12" src="https://github.com/user-attachments/assets/7ce7409e-be19-4451-a5cf-3754aa111b03" />
  <div align="left">
  </div>
  <p>Вышел -> Вошел по ключу (пароль не потребовали)</p>
  <img width="556" height="211" alt="14" src="https://github.com/user-attachments/assets/8d1c361a-88dd-41a3-8aeb-99935d52688c" />
</div>
