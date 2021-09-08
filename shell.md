## SHELL
    #!/bin/bash

### 并行
````
for ((i=0;i<5;i++));do
{
sleep 3;echo 1>>aa && echo ”done!”
} &
done
wait
# wait 等待前面的后台任务全部完成才往下执行
````