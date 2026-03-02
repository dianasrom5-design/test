graph TD
    %% Определение классов для стилизации под BPMN
    classDef pool fill:#f0f0f0,stroke:#333,stroke-width:2px;
    classDef lane fill:#fff,stroke:#333,stroke-dasharray: 5 5;
    classDef event fill:#fff5e6,stroke:#333,stroke-width:2px;
    classDef task fill:#f0f8ff,stroke:#333,stroke-width:2px;
    classDef gateway fill:#fffacd,stroke:#333,stroke-width:2px,shape=rhombus;

    %% Рисуем пул (контейнер процесса)
    subgraph Pool [Пассажир / Система такси]
        direction TB

        %% Дорожка для водителя (исполнитель)
        subgraph LaneDriver [Водитель]
            direction TB

            Start((Старт)) --> TaskAccept[Принять заказ<br>и подтвердить время]
            TaskAccept -->|Заказ принят| EndStart(( ))
            
            TaskArrive[Отметить прибытие<br>на точку] -->|Прибыл| TaskBeginRide[Начать поездку]
            TaskBeginRide --> EndProcess((Конец))
        end

        %% Дорожка для системы (автоматические проверки)
        subgraph LaneSystem [Система]
            direction TB

            SystemStart(( )) --> TimerPlan[Таймер<br>планового прибытия]
            
            TimerPlan -->|Время истекло| GatewayCheckArrival{Водитель<br>отметился?}
            
            GatewayCheckArrival -->|Нет| TimerFree[Таймер<br>бесплатного ожидания]
            GatewayCheckArrival -->|Да| MergeRide[Слияние<br>потоков]
            
            TimerFree -->|Время истекло| GatewayCheckArrival2{Водитель<br>приехал?}
            
            GatewayCheckArrival2 -->|Да| MergeRide
            GatewayCheckArrival2 -->|Нет| TimerPaid[Таймер<br>платного ожидания]
            
            TimerPaid -->|Каждую минуту| GatewayCheckArrival3{Проверка<br>прибытия}
            GatewayCheckArrival3 -->|Нет| TimerPaid
            GatewayCheckArrival3 -->|Да| StopTimer[Остановить таймер<br>и зафиксировать опоздание]
            
            StopTimer --> MergeRide
            MergeRide --> TaskBeginRide
        end
    end

    %% Связи между дорожками (передача потока управления)
    TaskAccept -.-> SystemStart
    TaskArrive -.-> GatewayCheckArrival
    TaskArrive -.-> GatewayCheckArrival2
    TaskArrive -.-> GatewayCheckArrival3

    %% Стилизация
    class LaneDriver,LaneSystem lane;
    class Start,EndProcess,EndStart,SystemStart event;
    class TaskAccept,TaskArrive,TaskBeginRide,StopTimer task;
    class GatewayCheckArrival,GatewayCheckArrival2,GatewayCheckArrival3 gateway;
