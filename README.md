# Analyse-statique-d-un-APK-avec-MobSF-dans-la-VM-Mobexler
Créer un dossier daté pour l'analyse
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 153447" src="https://github.com/user-attachments/assets/152671ba-a1d9-43ec-a81d-cfa1985e83cb" />
Puis acceder au dossier, mettez le APK dans le dossier, essayez de calculer et noter le hash SHA-256 de l'APK pour verifier l'integriter de l'APK .
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 154014" src="https://github.com/user-attachments/assets/1b59e998-609a-4e8e-8e1b-8203bed47aca" />
Documenter l'environnement d'analyse à travers un fichier de traçabilité
<img width="1121" height="273" alt="Capture d&#39;écran 2026-03-24 155105" src="https://github.com/user-attachments/assets/fe148c1d-d02f-4fd1-b9ef-d482dc0c1030" />
Lancer la machine virtuelle (Mobexler) et lancer MobSF
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 155153" src="https://github.com/user-attachments/assets/5926862f-1e14-4c89-9f21-6ec01cc24bbe" />
Dans un navigateur accéder à l'URL suivant (http://127.0.0.1:8000) et entrez le Username et le Password (mobsf/mobsf)
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 155353" src="https://github.com/user-attachments/assets/79a94d4d-10de-4ae9-81ca-a81d538d9ec1" />
Vous trouvez cette page en premier puis cliquez sur (Upload & Analyse)
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 155407" src="https://github.com/user-attachments/assets/b399d983-8e65-4662-a8f5-2d40afe0dc33" />
Cherchez l'APK que vous voulez tester
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 155537" src="https://github.com/user-attachments/assets/f2288a3b-1a02-4cf8-8dc8-ce63aff8b0c0" />
MobSF lance l'analyse (peut prendre plusieurs minutes selon la taille de l'APK)
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 155547" src="https://github.com/user-attachments/assets/92400ed6-1787-40a8-8bd9-0eda1cfcd23e" />
Dés que l'analyse termine le rapport va s'afficher dans votre page 
<img width="1920" height="1020" alt="Capture d&#39;écran 2026-03-24 160659" src="https://github.com/user-attachments/assets/80212349-f8a6-4378-901a-1ea9a218c404" />
Essayez de detecter les vulnérabiles qui existe dans votre application 
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 160829" src="https://github.com/user-attachments/assets/950f35b0-ee72-442c-9f29-b109add70ee5" />
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 160857" src="https://github.com/user-attachments/assets/ba1bf315-894f-46a5-b8dc-8df00c2ec288" />
<img width="1920" height="1020" alt="Capture d&#39;écran 2026-03-24 161018" src="https://github.com/user-attachments/assets/477d3b42-4ef0-4f58-a74c-bc990bddffcb" />
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 161130" src="https://github.com/user-attachments/assets/b424a1ff-9ff1-4c4a-bf2a-6557eca1382d" />
<img width="1920" height="1020" alt="Capture d&#39;écran 2026-03-24 161413" src="https://github.com/user-attachments/assets/f2576fd8-f75f-49ee-8867-904652a48a6f" />
Par exemple cette vulnerabilite montre que les informations ne doit pas etre afficher en clair
<img width="1920" height="1020" alt="Capture d&#39;écran 2026-03-24 162333" src="https://github.com/user-attachments/assets/c5596a5a-4af7-4e7e-a212-5cd928711cf0" />
<img width="1920" height="1020" alt="Capture d&#39;écran 2026-03-24 162350" src="https://github.com/user-attachments/assets/6ca61a84-a52f-4eec-a7e6-f35ab7e0eee7" />
Les URLS qui communique avec votre application 
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 162522" src="https://github.com/user-attachments/assets/94058360-0d26-44d0-a312-9e6dd2dea3ac" />
puis essayez de construire un rapport qui sert a monter tous les failles existant
<img width="1152" height="1017" alt="Capture d&#39;écran 2026-03-24 163245" src="https://github.com/user-attachments/assets/30ea314f-6ac6-4c61-a4ae-50d1415ccf8c" />
<img width="1920" height="1020" alt="Capture d&#39;écran 2026-03-24 164504" src="https://github.com/user-attachments/assets/25a6ee9a-4784-43da-afd1-23df277897ad" />

Le rapport complet generer par MobSF
[MobSF_Report_20260324.pdf](https://github.com/user-attachments/files/26220938/MobSF_Report_20260324.pdf)


