Welcome to the GoogleCalendarLibrary wiki!

Prima di iniziare, ricorda che per funzionare, le API di Google hanno bisogno di un CLIENT_ID. Il CLIENT_ID viene ottenuto dopo aver creato un progetto su Google Developers Console (https://console.developers.google.com) e aver richiesto l'autorizzazione ad utilizzare le specifiche API (Calendars, Maps, Gmail, ecc).
Il seguente link mostra come fare: 
https://weblizar.com/blog/get-google-calendar-client-id-and-client-secret-key/

Il CLIENT_ID viene generato a partire dal parametro, passato al momento della creazione delle credenziali, che specifica su quale dominio girerà il server. Segue che è importante anche specificare la porta (Es. http://localhost:8000)
Nello specifico caso dell'esempio, chiunque in possesso del nostro CLIENT_ID, potrà eseguire le API se lancerà il suo codice in localhost con la porta 8000, impersonando di fatto noi stessi.


***


Qui di seguito sono riportate le funzioni principali, con la definizione.

1. onSignIn()
2. signOut()
3. authenticate()
4. executeCreate()
5. deleteCalendar()
6. createEventOnCalendar()
7. delete_events()
8. listAllEvents()


***


1. Effettua il SignIn dell'utente che vuole usufruire di tali funzionalità
2. Esegue il SignOut dell'utente. Attenzione! Non viene eseguito il SignOut totale: questo significa che l'utente sarà fuori dalla specifica applicazione, ma rimarrà comunque loggato nelle altre applicazioni (YouTube, GoogleCalendar, ecc)
3. Autentica il programmatore, affinché venga riconosciuto da Google e gli sia garantita la possibilità di eseguire le API
4. Esegue la creazione di un Calendario, a partire da una stringa indicante il nome che si vuole dare
5. Cancella un calendario, a partire da una stringa indicante il nome del calendario da cancellare
6. Crea un evento in determinato calendario
7. Elimina tutti gli eventi a partire da una data, fino alla data odierna
8. Mostra a video tutti gli eventi di un calendario
