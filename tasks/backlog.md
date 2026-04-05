# Backlog

## Epic 1 — Project bootstrap
- stworzyć repo
- dodać podstawową strukturę katalogów
- skonfigurować provider AWS
- dodać zmienne wejściowe
- dodać tagowanie zasobów
- uruchomić terraform init, fmt, validate

## Epic 2 — Core networking
- utworzyć VPC
- utworzyć 2 public subnets
- utworzyć 2 private subnets
- utworzyć Internet Gateway
- utworzyć route table public
- utworzyć route table private
- skojarzyć subnety z route tables
- wypisać outputy: subnet IDs, VPC ID, CIDR

## Epic 3 — Optional outbound internet
- zdecydować: bez NAT czy z NAT
- jeśli z NAT: utworzyć Elastic IP
- utworzyć NAT Gateway w public subnet
- dodać route z private subnet do NAT

## Epic 4 — Security
- utworzyć SG dla Linux
- utworzyć SG dla Windows
- utworzyć minimalne reguły ingress/egress
- opisać reguły w README: kto z kim i po co

## Epic 5 — Access management
- utworzyć IAM role dla EC2
- dodać AmazonSSMManagedInstanceCore
- uruchomić Linux EC2
- uruchomić Windows EC2
- sprawdzić Session Manager
- opcjonalnie dodać interface VPC endpoints dla SSM

## Epic 6 — Connectivity tests
- test Linux → Windows po private IP
- test Windows → Linux po private IP
- test wybranego portu aplikacyjnego
- udokumentować wynik i przyczynę

## Epic 7 — Troubleshooting
- włączyć VPC Flow Logs
- przeanalizować 1 poprawny i 1 odrzucony flow
- zrobić checklistę debugowania
