## Performance graphs, comparing `XXH3` with other _portable_ non-cryptographic hashes :

__Bandwidth on large data (~100 KB)__
![H_bandwidth_bargraph](https://user-images.githubusercontent.com/750081/61976096-b3a35f00-af9f-11e9-8229-e0afc506c6ec.png)

__Bandwidth on x64 with various data size of len 2^N__
![H_bandwidth_x64](https://user-images.githubusercontent.com/750081/62815356-53bcc480-bb18-11e9-8bb5-699d4972fcb6.png)

__Bandwidth on x86 with various data size of len 2^N__ (32-bit friendliness)
![H_bandwidth_x86 (1)](https://user-images.githubusercontent.com/750081/62815374-85ce2680-bb18-11e9-8fc4-4cd06a32935d.png)


Following benchmarks concentrate on small data : 

__Throughput on small data of fixed length N__
Throughput tests try to generate as many hashes as possible. This is the easiest methodology for benchmark measurements, but mostly representative of "batch mode" scenarios.
![H_throughput_fixedS](https://user-images.githubusercontent.com/750081/62815468-8a470f00-bb19-11e9-9da5-f6c9db31a984.png)

__Throughput on small data of random length [1-N]__
When input size is a random length, it's much harder for the branch predictor to properly select the right path in the algorithm. The impact on performance can be major.
![H_throughput_randomS](https://user-images.githubusercontent.com/750081/62815500-ce3a1400-bb19-11e9-8a8a-6365e54960b3.png)

__Latency on small data of fixed length N__
Latency tests require the algorithm to complete one hash before starting the next one. This is generally more representative of situations where the hash is integrated into a larger algorithm.
![H_latency_fixedS](https://user-images.githubusercontent.com/750081/62815421-02610500-bb19-11e9-8bb7-42d1dd0fdb02.png)

__Latency on small data of random length [1-N]__
![H_latency_randomS](https://user-images.githubusercontent.com/750081/61976089-aedeab00-af9f-11e9-9239-e5375d6c080f.png)

