## 项目使用
前端webpack项目通常是localhost:端口号，此时如果端口号不是80或443，如8000，此时本地需要访问wei-xiaoyi.com,需要nginx,代理proxy-pass到http://127.0.0.1:8000,本地host文件添加一条127.0.0.1 wei-xiaoyi.com

常见做法

| webpack           | nginx                                                  | host                      |
| -------------     |:-------------:                                         | -----:                    |
|localhost:8000     |wei-xiaoyi.com-> http://127.0.0.1:8000                  | 127.0.0.1 wei-xiaoyi.com  |
|wei-xiaoyi.com:80  | 无                                                     | 127.0.0.1 wei-xiaoyi.com  |
|wei-xiaoyi.com:8000|wei-xiaoyi.com-> http://127.0.0.1(wei-xiaoyi.com):8000  | 127.0.0.1 wei-xiaoyi.com  |

注意host一直是127.0.0.1 wei-xiaoyi.com,webpack服务器端口不是80的就需要代理



      
                                               

     

