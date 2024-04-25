```mermaid
graph TD;
    A[Đồng bộ dữ liệu TPU 128Gbps của Tensorflow, Python AI AI/ML] --> B[GPU DDR4 33Mhz];
    B --> H[Không cấu hình Cl-GPU nếu xung nhịp CPU so với GPU > 10% bottleneck]
    B --> C[CPU 2.5GHz];
    C --> D[BUS RAM x64];
    D --> E[DDR3 RAM 1333Mh 0.8ns];
    D --> I[Không cấu hình Cl-GPU nếu DIM RAM khác nhau DDR3 với GPU DDR4/5/6]
    E --> F[Network CNA 25Gbps];
    E --> J[Không cấu hình Cl-GPU nếu NIC với Internal Swwitch Port 1 - 10 Gbps]
    F --> G[Cluster GPU giữa 2 Host Workstation]

```

Check kiểm tra xung nhịp CPU và GPU > 31% 

[https://pc-builds.com/bottleneck-calculator/result/0wT0XF/1/general-tasks/1920x1080/rkstation]rkstation]](https://pc-builds.com/bottleneck-calculator/result/0wT0XF/1/general-tasks/1920x1080/rkstation%5Drkstation%5D)]