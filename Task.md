# 태스크


# 상태
태스크는 다음 상태 중 하나의 상태를 가짐
- Running 실행중
    - 태스크가 실행중인 상태입니다.
- Ready 준비됨
    - 실행 가능하지만, 우선 순위가 높은 태스크 혹은, 우선순위가 같지만 다른 태스크가 실행중인 상태에 있기 때문에 실행이 불가능한 상태 입니다.
- Blocked 대기중
    - 지연 혹은 이벤트 대기중인 상태 입니다. 대기중에 있는 태스크는 항상 제한 시간을 가지고 있으며, 대기중인 태스크는 다른 태스크에게 순위를 양보 합니다.
- Suspended 중지됨
    - vTaskSuspend() 로 태스크를 중지하고, xTaskResume() 함수로 태스크의 중지 상태를 벗어날 수 있습니다. 중지 상태의 태스크는 스케줄링 되지 않으며, 제한시간을 명시하지 않습니다.

# 태스크 함수 구성

- 기본적으로 태스크는 무한 루프로 구현된다.
- **무한루프 혹은 태스크 종료를 명시해야 합니다.**
    - return 혹은 함수의 끝에 도달되며 함수가 종료되도록 하면 안됩니다. 태스크 함수를 무한루프로 구현하거나, `vTaskDelete()` 함수로 태스크의 종료를 명시해야 합니다. 
- 태스크는 우선순위를 가집니다.
- 
# 생성

`FreeRTOS` 에서 태스크를 생성하는 함수는 `xTaskCreate...()` 이다.

기본적으로 `FreeRTOS` 는 싱글코어 환경의 MCU를 대상으로 설계되어 있다.

하지만 `ESP32` 는 듀얼코어 CPU이기 때문에, 태스크를 생성할 때 태스크 실행을 원하는 CPU를 지정해 줄 수 있는 함수를 제공해 준다.

`PinnedToCore` 시리즈 함수를 사용하여 CPU를 지정하여 태스크를 생성할 수 있다.


## xTaskCreatePinnedToCore()

### 파라미터
- TaskFunction_t pxTaskCode
> 태스크 함수,  
  태스크 함수는 매게변수로 `void*`, 리턴타입을 `void` 로 해야합니다.
- const char* const pcName
> 태스크 이름, 디버깅 목적으로 사용됩니다.  
  `\0` 을 포함한 태스크의 최대 이름은 `configMAX_TASK_NAME_LEN` 에 정의되어 있습니다.
- const configSTACK_DEPTH_TYPE usStackDepth
> 태스크 스택의 크기, 바닐라 `FreeRTOS` 에서는 워드 단위로 정의되지만, `ESP-IDF` 에서는 바이트 단위로 정의됩니다. 
- void* const pvParameters
> 태스크 매게변수에 전달할 포인터
- UBaseType_ t uxPriority
> 작업 우선순위 입니다.  
> MPU 시스템을 지원하는 경우, `portPRIVILEGE_BIT` 매크로를 `OR` 연산해서 시스템 모드로 설정할 수 있습니다.  
> 숫자가 커질수록 우선순의가 높은 작업이며, 입력가능한 범위는 `0` ~ `(configMAX_PRIORITIES - 1)` 입니다.
- TaskHandle_t* const pxCreatedTask
> 태스크의 핸들러를 저장할 변수 포인터
- const BaseType_t xCoreID
> 태스크를 할당할 코어 번호  
> 0, 1, tskNO_AFFINITY 을 입력 합니다.  
> configNUM_CORES 보다 큰 값을 입력 시, 태스크 실행에 실패합니다.

### 리턴
- 작업이 성공적으로 생성된 경우 pdPASS 를 리턴하며, 그렇지 않은 경우 오류 코드를 리턴 합니다.

`FreeRTOS` 의 `xTaskCreate()` 함수에 대응 되는 함수 입니다.




## xTaskCreateStaticPinnedToCore()

## xTaskCreate()

## xTaskCreateStatic()