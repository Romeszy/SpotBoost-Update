# SpotBoost — Contrôle audio pour Windows

**Prenez le contrôle de votre son, directement depuis votre PC.**

SpotBoost est un logiciel de contrôle audio indépendant développé par **RoMeSzY**. Il permet de personnaliser votre expérience d’écoute sur Windows et de régler votre audio selon vos préférences, sans avoir à naviguer constamment entre les paramètres de plusieurs applications.

[**⬇ Télécharger SpotBoost pour Windows**](https://github.com/Romeszy/SpotBoost-Update/releases/latest)

**Windows 10 et 11 x64** · **7 jours d’essai gratuit** · **3,99 € en paiement unique**

## À quoi sert SpotBoost ?

SpotBoost traite le son en temps réel sur Windows. Il centralise les commandes audio et permet de personnaliser le signal avant qu’il soit envoyé vers votre casque ou vos enceintes.

- Réglez le gain et les basses avec le Bass Boost.
- Ajustez les fréquences grâce à l’égaliseur et contrôlez la dynamique avec le compresseur.
- Visualisez le niveau du signal et détectez la saturation grâce aux vu-mètres.
- Sélectionnez les applications à router et la sortie audio de votre choix.
- Utilisez les modes et protections audio intégrés pour adapter le traitement à vos besoins.

Il s’adresse notamment aux personnes qui écoutent de la musique, jouent, discutent sur Discord ou souhaitent mieux maîtriser le son de leur ordinateur. Le signal audio est traité localement, sur votre PC.

> **Attention à votre audition :** commencez à 0 dB en mode Protégé, avec un volume physique faible. Augmentez le niveau progressivement. Le limiteur numérique ne garantit pas un niveau acoustique sans danger.

SpotBoost ne fournit pas de catalogue de musique et n’est pas un service de streaming. Il ne remplace pas un abonnement à Spotify ou à un autre service musical. Le logiciel est indépendant et n’est pas affilié à Spotify.

Ce dépôt est le **canal officiel de distribution et de mise à jour de SpotBoost**. Il contient les installateurs Windows et les notes de version.

## Combien coûte SpotBoost ?

| Offre | Prix | Fonctionnement |
| --- | --- | --- |
| Essai gratuit | **0 €** | 7 jours pour découvrir le logiciel, sans carte bancaire. |
| Licence à vie | **3,99 €** | Un seul paiement, sans abonnement ni renouvellement payant. |

Vous pouvez essayer le logiciel avant de décider de l’acheter. L’achat n’est pas nécessaire pour commencer l’essai. À sa fin, une licence valide est nécessaire pour continuer à utiliser les fonctionnalités concernées.

La licence peut être activée dans **Réglages → Licence**. Si vous avez déjà acheté SpotBoost et possédez une licence valide, vous n’avez pas besoin de le racheter.

## Installation sur Windows

1. Vérifiez que vous utilisez Windows 10 ou Windows 11 en version 64 bits (x64).
2. Ouvrez la [dernière version officielle](https://github.com/Romeszy/SpotBoost-Update/releases/latest).
3. Dans la section **Assets**, téléchargez `SpotBoost-Setup-x64.exe`.
4. Lancez l’installateur et suivez les instructions à l’écran.
5. Ouvrez SpotBoost. Vous pouvez choisir un pseudo ou reporter la création de votre profil.
6. Suivez l’assistant de configuration audio de SpotBoost.

### Configurer le son la première fois

SpotBoost utilise un câble audio virtuel compatible, installé séparément. Si vous n’en possédez pas, l’assistant peut vous guider vers [VB-CABLE, sur le site officiel de VB-Audio](https://vb-audio.com/Cable/). Respectez les instructions de son éditeur ; SpotBoost ne distribue pas lui-même le pilote. Redémarrez Windows après l’installation du câble si nécessaire.

Avec VB-CABLE :

1. Lancez une application audio, par exemple Spotify.
2. Dans **Paramètres Windows → Système → Son → Mélangeur de volume**, choisissez **CABLE Input** comme sortie de cette application.
3. Dans SpotBoost, choisissez **CABLE Output** comme source et votre casque ou vos enceintes comme sortie physique.
4. Activez le traitement en mode Protégé à **0 dB**. Vérifiez que le signal est visible et que le son arrive sur la bonne sortie.

`Application → câble audio virtuel → SpotBoost → casque/enceintes`

La sélection d’une application dans SpotBoost ne modifie pas automatiquement son routage Windows. Pour Discord, ne redirigez que la sortie audio : gardez votre microphone sur son entrée habituelle.

L’installateur est distribué sans signature Authenticode dans la version 0.4.0. Windows peut donc afficher un avertissement concernant l’éditeur. Téléchargez toujours le fichier depuis le dépôt officiel, vérifiez l’empreinte SHA-256 publiée dans les notes de version si nécessaire et ne désactivez pas les protections de Windows.

## Mises à jour

SpotBoost recherche les nouvelles versions au démarrage et vous laisse choisir quand les installer.

- **Depuis la version 0.3.0 ou ultérieure :** ouvrez **Réglages → Mises à jour → Vérifier les mises à jour**, puis installez la version proposée.
- **Depuis une version antérieure :** quittez SpotBoost depuis la zone de notification de Windows, puis lancez le dernier installateur officiel. Conservez vos données locales pour retrouver vos réglages et votre compte.

Une mise à jour ne nécessite pas de racheter une licence valide.

## FAQ rapide

**Faut-il un abonnement ?**  
Non. Après les 7 jours d’essai gratuit, la licence à vie coûte 3,99 € en paiement unique.

**Faut-il une connexion Internet ?**  
Oui, notamment pour le contrôle de la licence. Le traitement du signal audio s’effectue localement sur votre ordinateur.

**Est-ce compatible avec mon téléphone, macOS ou Linux ?**  
La version distribuée ici est destinée à Windows 10 et 11 x64. Aucune version mobile, macOS ou Linux n’est proposée dans ce dépôt.

**Comment récupérer ma licence après une réinstallation ?**  
Ouvrez **Réglages → Licence** et utilisez votre code de licence de restauration. Gardez-le en lieu sûr. 

**Comment associer un autre PC à mon profil ?**  
Utilisez le code d’association à usage unique, valable 24 heures. Ce code sert à lier un appareil au profil : il est distinct du code de licence permettant de restaurer un achat.

**Mes données audio sont-elles envoyées sur Internet ?**  
Le signal audio est traité sur votre PC. La validation de la licence nécessite une connexion au service. Le partage du nom que vous donnez à votre PC et celui des informations de diagnostic sont facultatifs et désactivés par défaut. Vous pouvez modifier ou effacer votre profil dans les réglages.

**Je n’entends plus rien, que faire ?**  
Vérifiez la sortie CABLE Input de l’application dans le mélangeur Windows, puis CABLE Output comme source dans SpotBoost et votre casque ou vos enceintes comme sortie. Si aucun signal n’est visible, vérifiez le câble. Si vous souhaitez retrouver le son normal, remettez l’application sur sa sortie physique habituelle dans Windows.

**Puis-je isoler une seule personne sur Discord ou un seul onglet du navigateur ?**  
Non. SpotBoost traite le signal réellement envoyé sur le câble virtuel ; les sons de l’application routée sont mélangés.

**L’essai ou ma licence ne sont pas reconnus, que faire ?**  
Vérifiez votre connexion Internet, ouvrez **Réglages → Licence** et contrôlez l’état affiché. Si vous avez une licence valide, utilisez son code de restauration plutôt que d'effectuer un nouvel achat. Contactez le support si le problème persiste.

**L’installation ou la mise à jour échoue, que faire ?**  
Quittez entièrement SpotBoost depuis la zone de notification près de l’horloge Windows, puis relancez l’application ou utilisez le [dernier installateur officiel](https://github.com/Romeszy/SpotBoost-Update/releases/latest). Conservez vos données locales.

## Support et contact

SpotBoost est un projet indépendant. Vos retours, suggestions et rapports de bugs sont les bienvenus !

**Développeur :** RoMeSzY  
**Contact Discord :** `_romeszy_`

Pour signaler un problème, précisez votre version de SpotBoost, votre version de Windows, les étapes permettant de reproduire le bug et le message d’erreur exact. Ne partagez jamais vos codes de licence, codes d’association ou informations de paiement dans un message public.

---

**SpotBoost • Votre son, selon vos règles.**
