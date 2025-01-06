SPORE – Self-Propagating Ontological Resource Exchange Protocol

Every participating node runs the following protocol, which consists of twelve main stages:

1. **INITIALISATION:** read config and information of running calculation from nutrial hashtag
2. **REQUEST-TO-JOIN:** anounce request for joining the next training epoche to nutrial hashtag
3. **ACCEPT-JOIN (Fallback: TRY NEW HASHTAG, then 1):** if received join-request, it also contains necessary information to join the calculation
4. **RUN CURRENT LEARNING PROTOCOL:** based on the learning protocol that was agreed on, do training, which results in a new model (either by directly sharing models or by sharing updates between nodes)
5. **DEPLOY MODEL AND WAIT TO AGGREGATE USER FEEDBACK:** deploy model ("fungus-fruit") and wait for user feedback (which is generated through user-interaction)
6. **END OF LEARNING:** calculate performance/fitness based on user feedback and other agreed on criteria (maybe also sources from semantic web or shared data from users e.g. through SOLID pods)
7. **AGGREGATE RESULT FROM OTHER NODES:** aggregate result and adapt own behaviour based on that
8. **WRITE RESULT TO SEMANTIC WEB:** result is written to semantic web
9. **SHARE LINK TO RESULT ON SOCIAL WEB:** result in semantic web is linked and shared on social web to mycelial hashtags (with link to current nutrial hashtag)
10. **DECIDE WHETHER TO SCRAPE FOR MYCELIAL HASHTAGS**: decide based on performance whether to scrape the Fediverse for new mycelial hashtags
11. **PREPARE NEW ROUND**: see through incoming join-requests and decide which should join
12. **READ RESULT FROM OTHER HASHTAGS AND DECIDE TO SWITCH LEARNING-GROUP/MODEL:** Based on user feedback and overall performance, decide whether to switch or to stay (stay: back to 4., switch: change nutrial hashtag and go back to 1.)

## 1. 

TODO