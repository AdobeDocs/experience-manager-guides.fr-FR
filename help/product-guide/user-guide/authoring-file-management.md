---
title: Gestion des fichiers et des dossiers
description: Découvrez comment gérer les fichiers et les dossiers dans AEM Guides. Copiez et collez, faites glisser et déposez, supprimez, déplacez des fichiers et des dossiers en bloc et recherchez du contenu DITA.
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 042d1c46026ea8994a2b639f64b1dc2bde344cd4
workflow-type: tm+mt
source-wordcount: '3550'
ht-degree: 0%
---
# Gestion des fichiers et des dossiers {#id2116G0L08XA}

Cette section explique comment Adobe Experience Manager Guides gère les opérations de base sur les fichiers, telles que les opérations de copie, de collage, de glisser-déposer et de suppression. Les scénarios possibles sont les suivants :

## Copier/coller des fichiers

**Si le fichier a un nom lisible par l&#39;homme**

- *Si le fichier portant le même nom n&#39;existe pas dans le dossier de destination* : une nouvelle copie du fichier est créée et un UUID lui est également attribué. Ici, le nom de fichier est identique au nom de fichier d’origine.
- *Si le fichier portant le même nom existe déjà dans le dossier de destination* : une nouvelle copie du fichier est créée avec un suffixe \(comme nom_fichier0.extension\). Un UUID est également attribué au fichier nouvellement créé.


**Si le nom de fichier est basé sur un modèle UUID**

- *Si le fichier portant le même nom n&#39;existe pas dans le dossier de destination* : une nouvelle copie du fichier est créée et un nouvel UUID lui est également affecté au nouvel emplacement. Ici, le nom de fichier est identique à l’UUID.
- *Si le fichier portant le même nom existe déjà dans le dossier de destination* : une nouvelle copie du fichier est créée et un nouvel UUID lui est également attribué. Le nom du fichier est identique à l’UUID.

## Copie et collage de dossiers

**Copiez et collez un dossier au même emplacement**

- *Le dossier contient des fichiers dont les noms sont lisibles par l&#39;utilisateur* : une nouvelle copie du dossier est créée avec un suffixe \(comme nom_dossier0\). Un nouvel UUID est également affecté aux fichiers dans le dossier . Toutefois, les noms des fichiers ne changent pas.

- *Le dossier contient des fichiers dont les noms sont basés sur un modèle UUID* : une nouvelle copie du dossier est créée avec un suffixe \(comme foldername0\). Un nouvel UUID est également attribué à tous les fichiers du nouveau dossier. Les noms de fichiers sont également modifiés ; ils sont identiques au nouvel UUID.


**Copiez et collez un dossier à un autre emplacement**

- *Le dossier contient des fichiers dont les noms sont lisibles par l&#39;utilisateur* : une nouvelle copie du dossier est créée et un nouvel UUID est également attribué à tous les fichiers du dossier au nouvel emplacement. Ici, les noms de dossier ou de fichier ne changent pas.

- *Le dossier contient des fichiers dont les noms sont basés sur un modèle UUID* : une nouvelle copie du dossier est créée avec le même nom que le dossier d’origine. Un nouvel UUID est également attribué à tous les fichiers du nouveau dossier. Les noms de fichiers sont également modifiés ; ils sont identiques au nouvel UUID.

**Message de succès et notification**

L’opération de copier-coller pour les dossiers de l’interface utilisateur d’Assets s’exécute de manière asynchrone en arrière-plan, ce qui vous permet de continuer à travailler pendant que le système traite la demande. Un message pop-up s’affiche pour indiquer que le processus a été lancé.

![](images/copy-folders-success-popup.png){width="350"}

Une fois l’opération terminée, une notification de succès ou d’échec est déclenchée pour indiquer si l’opération a réussi ou échoué.

![](images/copy-folders-success-notification.png){width="650"}


## Glisser-déposer des fichiers

**Glisser-déposer avec des noms de fichier lisibles**

- *Effectuez un glisser-déposer au même emplacement* : les options suivantes vous sont proposées : **Écraser le(s) fichier(s) existant\**, **Conserver le(s) fichier(s)\**.

  ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

  Si vous choisissez l’option **Écraser le(s) fichier(s) existant(s)\**, le fichier en cours de chargement remplace la version de travail actuelle du fichier existant à l’emplacement d’origine. L&#39;UUID n&#39;est pas créé ni modifié.

  Si vous choisissez l’option **Conserver les deux fichiers\(s\)**, une nouvelle copie du fichier est créée avec un suffixe \(comme nom_fichier0.extension\). Un nouvel UUID est également affecté au fichier nouvellement copié.

  >[!NOTE]
  >
  ><i>Remarque : une nouvelle version sera créée pour le fichier chargé.</i> Un message s&#39;affiche lorsque votre administrateur active la fonction **Créer une nouvelle version du fichier téléchargé (create.ver.new.content)**. Lorsque cette fonctionnalité est activée, une nouvelle version est créée pour le fichier chargé. Pour plus d&#39;informations, consultez la section [Créer une nouvelle version pour le fichier téléchargé](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) de l&#39;article Gestion des versions.


  Si un fichier est déjà extrait pour des modifications par un autre utilisateur et que vous tentez de charger et de remplacer le fichier existant, il échoue et affiche une erreur.

  >[!NOTE]
  >
  >La fonctionnalité **Remplacer le fichier extrait lors du chargement** doit être désactivée par votre administrateur. Si cette fonctionnalité est activée, vous pouvez remplacer les fichiers extraits. Si la fonction n&#39;est pas activée, un fichier extrait ne peut pas être remplacé. Pour plus d’informations, consultez la section [Remplacer le fichier extrait lors du chargement](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload) de l’article Gestion des versions.


- *Faites glisser et déposez des fichiers à un autre emplacement* : une nouvelle copie du fichier est créée et un nouvel UUID lui est également affecté au nouvel emplacement. Ici, le nom de fichier est identique au nom de fichier d’origine.


**Glisser-déposer avec des noms de fichier basés sur un modèle UUID**

*Faites glisser et déposez un fichier au même emplacement* : les options suivantes vous sont proposées : **Remplacer le(s) fichier(s) existant(s)\**.

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

Lorsque le fichier est remplacé, le nom du fichier ou son UUID ne change pas.

><i>Remarque : une nouvelle version sera créée pour le fichier chargé.</i> Un message s&#39;affiche lorsque votre administrateur active la fonction **Créer une nouvelle version du fichier téléchargé (create.ver.new.content)**. Lorsque cette fonctionnalité est activée, une nouvelle version est créée pour le fichier chargé. Pour plus d&#39;informations, consultez la section [Créer une nouvelle version pour le fichier téléchargé](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) de l&#39;article Gestion des versions.


*Faites glisser et déposez le fichier à un autre emplacement* : les options suivantes vous sont proposées : **Écraser le(s) fichier(s) existant\**, **Déplacer le(s) fichier(s)\(s) vers un nouvel emplacement**.

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

Si vous choisissez l’option **Écraser le(s) fichier(s) existant(s)\**, le fichier en cours de chargement remplace le fichier existant à l’emplacement d’origine. L&#39;UUID n&#39;est pas créé ni modifié.

Si vous choisissez l’option **Déplacer le(s) fichier(s) vers un nouvel emplacement**, le fichier existant est déplacé vers l’emplacement actuel, puis il est remplacé par le fichier en cours de chargement. Le déplacement d’un fichier vers le nouvel emplacement n’interrompt aucune référence existante vers le fichier ou à partir de ce dernier.

><i>Remarque : une nouvelle version sera créée pour le fichier chargé.</i> Un message s&#39;affiche lorsque votre administrateur active la fonction **Créer une nouvelle version du fichier téléchargé (create.ver.new.content)**. Lorsque cette fonctionnalité est activée, une nouvelle version est créée pour le fichier chargé. Pour plus d&#39;informations, consultez la section [Créer une nouvelle version pour le fichier téléchargé](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) de l&#39;article Gestion des versions.

## Déplacer des fichiers en bloc {#move-files-bulk}

Experience Manager Guides est fourni avec l’outil de déplacement en bloc qui permet à un administrateur de déplacer un dossier contenant un grand nombre de fichiers d’un emplacement à un autre. Cet outil peut facilement déplacer des fichiers d’un ou plusieurs dossiers vers un autre dossier de votre référentiel Adobe Experience Manager. L’une des principales fonctionnalités de cet outil est qu’il déplace non seulement un grand nombre de fichiers, mais il conserve également les références aux fichiers déplacés et depuis ceux-ci. Vous pouvez ajuster le nombre de fichiers que vous pouvez déplacer par lots sans entraver les tâches de création et de publication.

>[!NOTE]
>
> L’outil de déplacement en bloc fonctionne uniquement au niveau du dossier. Si vous souhaitez déplacer des fichiers de rubrique ou de mappage individuels, utilisez l’outil de déplacement standard de l’interface utilisateur d’Assets de Adobe Experience Manager.

Voici quelques-unes des fonctionnalités fournies par l’outil de déplacement en bloc :

- Vous pouvez ajuster le nombre de fichiers à traiter dans chaque lot. Cela peut nécessiter l’exécution de quelques tests avant d’atteindre un nombre optimal que votre système peut facilement gérer.
- Les services de création et de publication s’exécutent correctement, sans interruption de l’opération de déplacement.
- Contrôlez entièrement l’intervalle de temps entre les processus \(exécution de\) par lots suivants. Cet intervalle de temps garantit que l’opération de post-traitement est terminée avant de démarrer le lot de fichiers suivant.

- Gestion automatique des dossiers de même nom. Cette fonctionnalité permet de s’assurer que même si des dossiers portant le même nom sont déplacés, ils ne sont pas remplacés.

- Gestion automatique des références vers et depuis les fichiers en cours de déplacement.


Vous devez tenir compte des points suivants avant d’exécuter le traitement par lots :

- Si vous envisagez de déplacer des sujets en cours de révision, vous devez fermer le processus de révision pour tous ces sujets avant de les déplacer. Si vous ne fermez pas la tâche de révision, le processus de révision sera interrompu.
- Vous ne devez exécuter qu’une seule opération de déplacement en bloc à tout moment sur le système. Cela permet de gérer correctement les références aux rubriques déplacées et à partir de celles-ci.


Pour déplacer des fichiers en bloc, procédez comme suit :

1. Select le logo Adobe Experience Manager en haut et choisissez **Outils**.
1. Select **Guides** dans la liste des outils.
1. Select de la mosaïque **Outil de déplacement en bloc**.
1. La page Outil de déplacement en bloc s’affiche en fonction de votre configuration. Fournissez les informations suivantes sur la page **Outil de déplacement en bloc** :

   <details>

   <summary> Services cloud et système de fichiers basé sur l’UUID On-Premise </summary>

   ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Sélectionner <img src="images/info-icon.svg" width="25"> près de n’importe quel champ pour en savoir plus.


   - **Ajouter un suffixe aux dossiers en double** : si vous déplacez des dossiers portant le même nom, vous devez sélectionner cette option. Par exemple, dans la capture d’écran précédente, le **chemin Source** contient le nom des dossiers à déplacer. Le dossier nommé topic existe à deux emplacements différents : test-A et test-B. Lorsque vous sélectionnez cette option, les dossiers sont déplacés avec succès. Le premier dossier déplacé sera nommé topic tandis que le deuxième dossier sera nommé topic0. L’opération de déplacement ajoute un suffixe dans la série séquentielle \(0, 1, 2, etc.\) aux dossiers portant le même nom.

     Si vous déplacez des dossiers portant le même nom sans sélectionner cette option, l’opération est abandonnée avec un message.

   - **Chemin d’accès Source\(s\)** : indiquez l’emplacement des dossiers à déplacer.

     - **Dossier De Navigation De Select**  <img src="images/browse-folder-icon.svg" width="25"> pour ouvrir la boîte de dialogue **Chemin Select**. Select les dossiers à déplacer et choisissez **Select** pour terminer le processus. Vous pouvez sélectionner plusieurs dossiers placés à différents emplacements dans l’explorateur de chemins d’accès. Le chemin d’accès aux dossiers sélectionnés est conservé, ce qui vous permet de les consulter ou de les modifier facilement lorsque vous rouvrez la boîte de dialogue.

     - Vous pouvez également saisir ou copier et coller l’emplacement source. Appuyez sur Entrée pour ajouter le dossier à la liste.

       Les dossiers sélectionnés sont répertoriés avec leur chemin d’accès. Pointez sur la balise du dossier pour afficher le chemin d’accès complet.
     - Vous pouvez également supprimer n’importe quel dossier en sélectionnant **Supprimer** <img src="images/remove-folder.svg" width="25"> près du dossier.


   - **Chemin de destination** : indiquez l’emplacement où vous souhaitez déplacer les dossiers sources.

     - **Dossier De Navigation De Select** <img src="images/browse-folder-icon.svg" width="25"> pour ouvrir la boîte de dialogue parcourir le fichier. Select l’emplacement où vous souhaitez déplacer les dossiers sources. et choisissez Select pour terminer le processus.
     - Vous pouvez également saisir ou copier et coller le chemin de destination.

     Le dossier sélectionné s’affiche avec son chemin d’accès dans la zone de texte.


   - Select **Déplacement en bloc**.

     Le système commence à déplacer les fichiers de l’emplacement source vers l’emplacement de destination. Une fois le processus terminé, un résumé du processus de déplacement s’affiche à droite de la page.

     ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

   </details>

   <details>

   <summary> Système de fichiers On-premise non basé sur UUID </summary>

   ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Sélectionner <img src="images/info-icon.svg" width="25"> près de n’importe quel champ pour en savoir plus.

   - **Taille du lot** : indiquez le nombre de fichiers à déplacer dans un seul lot. Les valeurs par défaut sont de 50 fichiers.
   - **Intervalle de veille (secondes)** : indiquez le temps, en secondes, que le processus doit attendre avant de démarrer le lot suivant. Pendant cet intervalle de mise en veille, le système corrige les références aux fichiers déplacés et à partir de ces fichiers. L’intervalle de veille par défaut est de 60 secondes.


   - **Ajouter un suffixe aux dossiers en double** : si vous déplacez des dossiers portant le même nom, vous devez sélectionner cette option. Par exemple, dans la capture d’écran précédente, le **chemin Source** contient le nom des dossiers à déplacer. Le dossier nommé topic existe à deux emplacements différents : test-A et test-B. Lorsque vous sélectionnez cette option, les dossiers sont déplacés avec succès. Le premier dossier déplacé sera nommé topic tandis que le deuxième dossier sera nommé topic0. L’opération de déplacement ajoute un suffixe dans la série séquentielle \(0, 1, 2, etc.\) aux dossiers portant le même nom.

     Si vous déplacez des dossiers portant le même nom sans sélectionner cette option, l’opération est abandonnée avec un message.

   - **Mettre à jour les références des fichiers extraits** : si vous déplacez des dossiers contenant des fichiers extraits, il est recommandé de sélectionner cette option. Si vous sélectionnez cette option, tous les fichiers qui sont extraits seront enregistrés et archivés avec une nouvelle révision. Cette nouvelle révision est ensuite déplacée vers l’emplacement de destination.

     Si vous ne sélectionnez pas cette option, les fichiers extraits sont déplacés vers le dossier de destination dans le même statut d’extraction. Cependant, il pourrait y avoir une certaine perte de données dans ce processus de déplacement.


   - **Chemin d’accès Source\(s\)** : indiquez l’emplacement des dossiers à déplacer.

     - **Dossier De Navigation De Select**  <img src="images/browse-folder-icon.svg" width="25"> pour ouvrir la boîte de dialogue **Chemin Select**. Select les dossiers à déplacer et choisissez **Select** pour terminer le processus. Vous pouvez sélectionner plusieurs dossiers placés à différents emplacements dans l’explorateur de chemins d’accès. Le chemin d’accès aux dossiers sélectionnés est conservé, ce qui vous permet de les consulter ou de les modifier facilement lorsque vous rouvrez la boîte de dialogue.

     - Vous pouvez également saisir ou copier et coller l’emplacement source. Appuyez sur Entrée pour ajouter le dossier à la liste.

       Les dossiers sélectionnés sont répertoriés avec leur chemin d’accès. Pointez sur la balise du dossier pour afficher le chemin d’accès complet.
     - Vous pouvez également supprimer n’importe quel dossier en sélectionnant **Supprimer** <img src="images/remove-folder.svg" width="25"> près du dossier.


   - **Chemin de destination** : indiquez l’emplacement où vous souhaitez déplacer les dossiers sources.

     - **Dossier De Navigation De Select** <img src="images/browse-folder-icon.svg" width="25"> pour ouvrir la boîte de dialogue parcourir le fichier. Select l’emplacement où vous souhaitez déplacer les dossiers sources. et choisissez Select pour terminer le processus.
     - Vous pouvez également saisir ou copier et coller le chemin de destination.

       Le dossier sélectionné s’affiche avec son chemin d’accès dans la zone de texte.

   - Select **Déplacement en bloc**.

     Le système commence à déplacer les fichiers de l’emplacement source vers l’emplacement de destination. Une fois le processus terminé, un résumé du processus de déplacement s’affiche à droite de la page.
     ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
</details>

## Recherche de contenu DITA

Par défaut, Adobe Experience Manager ne reconnaît pas le contenu DITA. Par conséquent, il ne fournit aucun mécanisme pour rechercher du contenu DITA dans son référentiel. Experience Manager Guides ajoute une couche au-dessus de Adobe Experience Manager, ce qui permet à Adobe Experience Manager de comprendre et de traiter le contenu DITA. La fonction Rechercher du contenu DITA de Experience Manager Guides vous permet de rechercher du contenu DITA dans le référentiel Adobe Experience Manager.

>[!NOTE]
>
>Votre administrateur système peut configurer le composant de recherche **Élément DITA**, puis vous pouvez utiliser la fonctionnalité à partir de l’interface utilisateur d’Adobe Experience Manager Assets. Pour plus d’informations, *Ajoutez le composant de recherche d’éléments DITA dans la section UI Assets* dans Installer et configurer Adobe Experience Manager Guides as a Cloud Service.

La fonction de recherche vous permet d’effectuer les opérations suivantes :

- Recherchez du contenu DITA en fonction d&#39;une valeur d&#39;élément, par exemple `author`= xml.
- Recherchez du contenu DITA en fonction d&#39;une valeur d&#39;attribut, par exemple `@platform`= windows
- Utilisez une combinaison d&#39;élément DITA et de valeur d&#39;attribut ; par exemple, `author`= xml `AND` `@platform`= windows

Pour rechercher du contenu DITA dans le référentiel Adobe Experience Manager, procédez comme suit :

1. Ouvrez l’interface utilisateur d’Assets.

1. Dans le rail de gauche, sélectionnez **Filtres**.

   ![](images/left-rail-filter.png){width="450" align="center"}

   Les options de filtrage du contenu s’affichent dans le rail de gauche. Vous trouverez également l&#39;option de filtrage, DITA Element, qui est utilisé pour filtrer le contenu DITA.

   ![](images/dita-element-search.png){width="450" align="center"}

1. *\(Facultatif\)* Dans le champ **Répertoire de recherche Select**, recherchez l’emplacement dans lequel vous souhaitez effectuer une recherche.

1. Dans le filtre **Élément DITA**, fournissez **Nom de l&#39;élément**, **Attribut** et une valeur que vous souhaitez rechercher. Par exemple, pour rechercher des documents dont l’élément `author` est de l’auteur `@type`, vous devez fournir les informations comme illustré dans la capture d’écran suivante :

   ![](images/search-params.png){width="650" align="center"}

   Les critères de recherche saisis dans l&#39;élément **DITA** s&#39;affichent en haut de la barre de recherche. Les fichiers correspondant aux critères de recherche s’affichent dans la zone **Résultats de la recherche**.

   Tenez compte des points suivants lors de la spécification des critères de recherche :

   - Pour rechercher une expression exacte, saisissez-la dans le champ Valeur entre guillemets `"`recherche d&#39;expression`"`.
   - Vous pouvez ajouter jusqu&#39;à 3 critères de recherche d&#39;élément DITA.
   - Si vous spécifiez plusieurs critères de recherche, ils sont tous combinés à l’aide de la logique ET.
   - Vous ne pouvez pas utiliser de caractère générique dans vos critères de recherche. Par exemple, pour rechercher la plateforme \(attribute\) avec la valeur Windows, vous ne pouvez pas spécifier \*form ou Windows?s.

**Filtre du statut de passage en caisse dans la recherche**

En plus du filtre d’élément DITA, Experience Manager Guides vous permet également de rechercher du contenu en fonction de son statut de passage en caisse. Cela s’avère utile lorsque vous souhaitez filtrer rapidement les fichiers que vous êtes en train d’extraire et que vous souhaitez les archiver à nouveau.

Effectuez les étapes suivantes pour rechercher des fichiers en fonction de leur statut d’extraction :

1. Ouvrez l’interface utilisateur d’Assets.

1. Select **Filtre** dans le rail de gauche.
1. Saisissez votre mot-clé de recherche dans la barre de recherche.
1. Appliquez les filtres requis à partir du rail de gauche.

   Par exemple, vous pouvez appliquer le filtre **État de passage en caisse** pour afficher les rubriques extraites ou archivées. Vous pouvez affiner davantage cette liste en choisissant l&#39;utilisateur ou le groupe dans la liste Extrait par .

   Le résultat de la recherche s’affiche.


## Supprimer les fichiers

La suppression de fichiers du référentiel Adobe Experience Manager est une fonctionnalité restreinte, qui est contrôlée par votre administrateur système. Selon les configurations, la suppression de fichiers peut être limitée s’ils sont :

- Extrait
- Disposer de références entrantes ou sortantes

Vous pouvez également supprimer des fichiers uniquement si vous appartenez à un groupe d’utilisateurs spécifique disposant de droits de suppression sur les fichiers.

>[!NOTE]
>
> Pour plus d’informations sur les configurations de la gestion des fichiers, consultez les sections *Empêcher la suppression des fichiers extraits* et *Empêcher la suppression des fichiers référencés* dans Installer et configurer Adobe Experience Manager Guides as a Cloud Service.

Si votre administrateur a accordé l’autorisation de suppression de fichier à tous les utilisateurs, le message suivant s’affiche lorsque vous supprimez des fichiers contenant des références :

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

Dans ce scénario, vous pouvez forcer la suppression de fichiers sans supprimer les références entrantes ou sortantes des fichiers.

Si les autorisations de suppression sont accordées à un groupe d’utilisateurs spécifique, le message ci-dessus s’affiche également pour les utilisateurs appartenant à ce groupe. Toutefois, pour les autres utilisateurs, le message suivant s’affiche :

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

Dans ce scénario, les utilisateurs ne seront pas autorisés à supprimer des fichiers tant que toutes les références entrantes et sortantes n’auront pas été supprimées.

## Utiliser des médias et d&#39;autres fichiers non DITA

Les fichiers non DITA, tels que les images, les fichiers multimédias, les fichiers ZIP, les fichiers PDF et les fichiers DOCX, font partie intégrante de votre contenu. Lors du chargement et de la gestion de votre contenu, vous devrez peut-être également vous reporter aux versions précédentes de ces fichiers.

Adobe Experience Manager Guides vous permet de prévisualiser des fichiers non DITA, d&#39;afficher leur historique de versions et de gérer les libellés de version. Vous pouvez utiliser les libellés de version pour identifier des versions spécifiques des fichiers pour les versions de contenu et la gestion de base.

Vous pouvez gérer les versions des fichiers non DITA via l’interface utilisateur d’Assets ou directement à partir de l’éditeur.

### Utilisation de l’éditeur

Vous pouvez ouvrir des fichiers non DITA directement dans l’éditeur pour prévisualiser leur contenu et gérer leurs versions sans accéder à l’interface utilisateur d’Assets.

>[!NOTE]
>
> Les fichiers non DITA tels que les images, les fichiers multimédias, les fichiers ZIP, les PDF et les fichiers DOCX s&#39;ouvrent en mode non modifiable dans l&#39;éditeur. Vous pouvez afficher leurs versions et gérer les libellés de version, mais vous ne pouvez pas modifier leur contenu directement à partir de l’éditeur.


Pour afficher et gérer l&#39;historique des versions et les libellés d&#39;un fichier non DITA, procédez comme suit :

1. Ouvrez l’**Éditeur** et accédez au fichier non DITA requis dans l’Explorateur.
2. Double-cliquez sur le fichier pour l’ouvrir dans l’éditeur.

   Le fichier s’ouvre dans un nouvel onglet et affiche son aperçu.

   >[!NOTE]
   >
   > Pour les fichiers dont le rendu est impossible, une miniature ou un rendu disponible s’affiche dans l’éditeur. Si un aperçu n’est pas disponible, un message d’espace réservé approprié s’affiche.

   Les informations de version actuelle du fichier sélectionné s&#39;affichent dans la [Barre d&#39;outils](./web-editor-toolbar.md).

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. Select le menu déroulant **Menu** de la barre d’outils et sélectionnez l’une des options suivantes :

   - **Historique des versions** : ouvre la boîte de dialogue Historique des versions, dans laquelle vous pouvez afficher les versions disponibles du fichier, ainsi que les libellés et commentaires associés. Vous pouvez comparer des versions et revenir à une version antérieure.

   - **Libellé de version** : ouvre la boîte de dialogue Libellé de version, dans laquelle vous pouvez sélectionner une version dans la liste déroulante et afficher ses libellés associés. Vous pouvez ajouter ou mettre à jour des libellés de version à l’aide des options disponibles. La boîte de dialogue affiche également un aperçu de la version de fichier sélectionnée, le cas échéant.

   Pour plus d&#39;informations, consultez les sections Historique des versions et Libellés de version dans la barre d&#39;outils [de l&#39;éditeur](./web-editor-toolbar.md#menu-dropdown).

4. Apportez les modifications requises aux libellés de version ou vérifiez les informations de version.

### Utilisation de l’interface utilisateur d’Assets

Pour afficher l&#39;historique des versions d&#39;un fichier non DITA, procédez comme suit :

1. Accédez au fichier dans l’**interface utilisateur d’Assets**.
1. Select fichier pour lequel vous souhaitez afficher l’historique des versions.
1. Dans le rail de gauche, sélectionnez **Historique des versions** et sélectionnez une version.
1. Vous pouvez également afficher les miniatures des différentes versions sous Historique des versions.

   Par exemple, l’option de gestion des versions disponible pour un fichier image s’affiche comme suit :

   ![](images/media-version-history-icon.png){align="center"}

   De même, l’option de gestion des versions d’un fichier PDF s’affiche comme suit :

   ![](images/pdf-version-management.png){align="center"}

1. Dans la liste des versions, sélectionnez celle que vous souhaitez utiliser comme version de base et sélectionnez **Aperçu de la version**. La prévisualisation de la version sélectionnée s’affiche dans la fenêtre Aperçu de la version .

   ![](images/media-version-preview.png){width="650" align="center"}

Vous pouvez également gérer les libellés de version du fichier à partir du panneau Historique des versions .





**Rubrique parente :**&#x200B;[&#x200B; Gérer le contenu](authoring.md)
