- [[« Home|Home]] 
- [[« System-Design-Interview-(Part-I)|System-Design-Interview-(Part-I)]]

## YouTube‑like Video Platform
Assume 100 million daily active users. 
- Each watches 10 videos/day on average. 
- Average video size is 50 MB. Retention: 3 years.

QPS (video views):  
100M × 10 ÷ 86,400 ≈ 11,500 views/sec  
Peak ≈ 23,000 views/sec

Storage:  
Daily storage = 100M × 10 × 50 MB = 50 PB/day  
Three‑year retention ≈ 50 PB × 365 × 3 ≈ 54,000 PB (~54 EB)