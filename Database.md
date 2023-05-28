### OUR DATABASE FORMAT
- Our database is based on NoSQL database type and it's made in use Google Firestore.
- It consist of three collections: event, expense and summary

## EVENT COLLECTION
- The event collection is consisting from documents with unique id
- Each document contain fields: 
1. **add_date** : date of creating event
2. **creator** : id of creator
3. **description** : description of event
4. **name** : name f event
5. **summary** : id of summary of event when it's closed ( default null )
6. **array of expenses** : array in which each index hold id of some expense
7. **array of users** : array in which each index hold id of event member


