# LAB-5-Reverse-Engineering-de-UnCrackable-Level-22
Le lancement de l'APK UnCrackable-Level2.apk dans JADX:
<img width="963" height="56" alt="image" src="https://github.com/user-attachments/assets/c115f315-5b52-4b6b-b732-ec9cce66a16c" />
<img width="810" height="413" alt="image" src="https://github.com/user-attachments/assets/015a6f0b-61cd-40ec-b367-9f6e2d230b15" />

Dans JADX, j'ai ouvert la classe CodeCheck dans le package sg.vantagepoint.uncrackable2. Elle contient deux éléments essentiels : Une méthode déclarée native :

javaprivate native boolean bar(byte[] bArr);

Une méthode a() qui l'appelle :

javapublic boolean a(String str) { return bar(str.getBytes()); }

La chaîne saisie par l'utilisateur est convertie en tableau d'octets puis passée à bar(). Le mot-clé native indique que cette méthode est implémentée non pas en Java, mais dans une bibliothèque native (C/C++).
<img width="826" height="248" alt="image" src="https://github.com/user-attachments/assets/0ddc5261-555c-40f0-86e5-a12933ecece6" />

Lancement de Ghidra:
<img width="963" height="38" alt="image" src="https://github.com/user-attachments/assets/68038fe8-f91a-4f9b-8886-6fb9fcb1660d" />

<img width="1006" height="1026" alt="image" src="https://github.com/user-attachments/assets/1a9aaf88-330e-4365-9727-52d526f6eba9" />

<img width="1915" height="988" alt="image" src="https://github.com/user-attachments/assets/ef26e96e-1c57-4d3a-90c4-8c90cc063291" />
Décodage hexadécimal de la chaine dans Python:
<img width="917" height="182" alt="image" src="https://github.com/user-attachments/assets/1a3f2a13-dfa6-4559-a5eb-72b4096f648e" />
Inversion de la chaîne dans Python:
<img width="628" height="42" alt="image" src="https://github.com/user-attachments/assets/0bd1fa6b-0ee8-4713-bdcf-2897b0e43c0f" />
Secret final obtenu:
<img width="507" height="58" alt="image" src="https://github.com/user-attachments/assets/3eddbe78-da68-44bf-840c-0b10146d9f82" />
Checkpoint final : Le challenge UnCrackable Level 2 est résolu par analyse statique.
