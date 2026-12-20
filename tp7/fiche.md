## Partie 1

 ### 1. Quelles machines se parlent ? Laquelle a commencé ?

   On peux voir que 00:25:b3:bf:91:ee et 00:26:0b:31:07:33 se parlent. 00:25:b3:bf:91:ee a commencer la discution
   <img width="1338" height="18" alt="image" src="https://github.com/user-attachments/assets/c60cc525-e166-4e90-ad09-3b5eb328a66b" />

 ### 2. Que fait-elle ? Dites-le en une phrase, avec la preuve.

  On peux voir que une des ips envoie enormenet de requetes a l autre, on peux supposer qu il scane ses ports
  <img width="642" height="41" alt="image" src="https://github.com/user-attachments/assets/feff7cc0-e70c-4c4f-a785-d17bd7b3c3b4" />
  <img width="290" height="307" alt="image" src="https://github.com/user-attachments/assets/41bd8e88-3ccb-4fa4-975b-b57cf3d41f0a" />


 ### 3. Combien de ports différents contacte-t-elle, et en combien de temps ?

  Il test environ 1990 port en 23 secondes
  <img width="308" height="14" alt="image" src="https://github.com/user-attachments/assets/4df879c1-a12e-4ba9-9859-2e5cdc30caa1" />

### 4. Lesquels répondent ? Que veut dire chaque réponse ?

    
  Il y a ces ports qui repondent: <img width="689" height="112" alt="image" src="https://github.com/user-attachments/assets/c1c928e8-e8b7-4253-938a-dad1d66d460c" />

  Cela signifie que ces ports sont ouvert

     
### 5. Côté ATT&CK : dans quelle tactique la rangez-vous ? Deux tactiques sont possibles pour ce genre d'action : laquelle ici, et pourquoi ?

  Reconaissance : le scan vient de l'extérieur, avant que l'attaquant ait un accès. (Dans ce cas c est celui la)

  Découverte : le scan part d'une machine déjà compromise à l'intérieur du réseau.
  
## Partie 2

| Parade | Tactique | Étape cassée |
|---|---|---|
| Authentification multifacteur | Harden | Connexion avec le mot de passe volé |
| Désactivation des comptes inutilisés | Harden | Entrée par le vieux compte VPN |
| Analyse des connexions inhabituelles | Detect | Connexion suspecte au VPN |
| Segmentation du réseau | Isolate | Déplacement vers les systèmes importants |








