                         INTERNET
                            |
                     Internet Gateway
                            |
                    INTERNET-FACING ALB
                       /          \
                    AZ-A           AZ-B
                     |              |
                PUBLIC SUBNET  PUBLIC SUBNET
                     |              |
                     +------ALB-----+
                            |
                       TARGET GROUP
                            |
                   AUTO SCALING GROUP
                      /         \
                   EC2-A        EC2-B
                  PRIVATE      PRIVATE
                  SUBNET       SUBNET
                    AZ-A         AZ-B

              Min: 2 | Desired: 2 | Max: 5
              Target Tracking: CPU 50%
