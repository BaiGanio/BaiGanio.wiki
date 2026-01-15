- [[« Home|Home]] 
- [[« System-Design-Interview-(Part-I)|System-Design-Interview-(Part-I)]]

## WhatsApp‑like Messaging System
Assume 1 billion users, 60% daily active. 
- Each active user sends 20 messages/day.  
- Average message size: 200 bytes. Retention: 1 year.

QPS (messages sent):  
600M × 20 ÷ 86,400 ≈ 140,000 messages/sec  
Peak ≈ 280,000 messages/sec

Storage:  
Daily storage = 600M × 20 × 200 B ≈ 2.4 TB/day  
One‑year retention ≈ 2.4 TB × 365 ≈ 876 TB (~0.9 PB)
