## Performance graphs, comparing `XXH3` with other _portable_ non-cryptographic hashes :

### Table summary, bandwidth on large data (~100 KB)

Platform : Intel i7-9700K, Ubuntu x64 20.04, clang v10.00

| Hash Name     | Width | Hash Speed (GB/s) |
| ---------     | ----- | ----------------- |
| XXH3 (AVX2)   |    64 | 60.5 GB/s         |
| MeowHash (AES)|   128 | 58.2 GB/s         |
| XXH128 (AVX2) |   128 | 55.8 GB/s         |
| XXH3 (SSE2)   |    64 | 34.7 GB/s         |
| XXH128 (SSE2) |   128 | 29.6 GB/s         |
| _RAM sequential read_ | N/A | 28.0 GB/s   |
| XXH64         |    64 | 18.4 GB/s         |
| XXH32         |    32 |  9.2 GB/s         |

_Note_ : several of these algorithms are effectively _faster than RAM_. Their full speed can only be leveraged when hashing data segments already present in cache.

### Graph : Bandwidth on large data (~100 KB)
![H_bandwidth_bargraph](https://user-images.githubusercontent.com/750081/61976096-b3a35f00-af9f-11e9-8229-e0afc506c6ec.png)

### Bandwidth on x64 with various data size of len 2^N
![H_bandwidth_x64](https://user-images.githubusercontent.com/750081/62815356-53bcc480-bb18-11e9-8bb5-699d4972fcb6.png)

### Bandwidth on x86 with various data size of len 2^N (32-bit friendliness)
![H_bandwidth_x86 (1)](https://user-images.githubusercontent.com/750081/62815374-85ce2680-bb18-11e9-8fc4-4cd06a32935d.png)


## Benchmarks concentrating on small data : 

In many use cases, the generated hash value can be used to populate a hash table or a bloom filter. In these scenarios, it's frequent that the hash algorithm is just a part of a larger system, such as a database, and it will be requested to hash a _lot_ of rather small objects.
When hashing small objects, hash properties can vary vastly compared to hashing "large" inputs. Some algorithms, for example, may have a long start or end stages, which become non negligible, if not dominant, for small inputs. The below tests try to capture these characteristics.

#### Throughput on small data of fixed length N
Throughput tests try to generate as many hashes as possible. This is the easiest methodology for benchmark measurements, but is only representative of a "batch mode" scenarios, and even then, requires that all inputs feature exactly the same length.
![H_throughput_fixedS](https://user-images.githubusercontent.com/750081/62815468-8a470f00-bb19-11e9-9da5-f6c9db31a984.png)

#### Throughput on small data of random length [1-N]
When input size is a random length, it's much harder for the branch predictor to properly select the right path in the algorithm. The impact on performance can be major.
![H_throughput_randomS](https://user-images.githubusercontent.com/750081/62815500-ce3a1400-bb19-11e9-8a8a-6365e54960b3.png)

#### Latency on small data of fixed length N
Latency tests require the algorithm to complete one hash before starting the next one. This is generally more representative of situations where the hash is integrated into a larger algorithm.
![H_latency_fixedS](https://user-images.githubusercontent.com/750081/62815421-02610500-bb19-11e9-8bb7-42d1dd0fdb02.png)

#### Latency on small data of random length [1-N]
![H_latency_randomS](https://user-images.githubusercontent.com/750081/61976089-aedeab00-af9f-11e9-9239-e5375d6c080f.png)

