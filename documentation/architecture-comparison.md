# Architecture comparison

| Criteria | Monolithic | Microservices |
|---|---|---|
| Structure | One integrated application | Independent services |
| Deployment | Application deployed as one unit | Services can be deployed independently |
| Scaling | Often scale the entire application | Scale selected services |
| Fault isolation | A failure may affect more of the application | Failures can be isolated when designed well |
| Development complexity | Often simpler to start | More distributed-system complexity |
| Technology flexibility | Usually more uniform | Services can use different technologies |

## Recommendation
I would choose microservices for the long-term online food ordering platform because orders, payments and delivery can be deployed and scaled independently as demand grows. Well-designed fault isolation can reduce the impact of failures in individual services. For an initial small prototype, a monolith may be easier to develop and operate.
