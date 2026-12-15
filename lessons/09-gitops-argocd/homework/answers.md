# שיעור 9 — GitOps: תשובות

> **הערות על הסביבה שלי:**
> - ב-cluster עדיין רצה ShopList משיעור 6 על הדלת 30080, ולכן ב-`values.yaml` מוגדר `frontend.nodePort: 30081`. את האפליקציה פתחתי דרך `kubectl port-forward -n shop service/frontend 8081:80`, בכתובת `http://localhost:8081`.
> - הסינון של NetFree חוסם את המחסן `ecr-public.aws.com`, שממנו Argo CD מוריד את `redis`. הורדתי את אותו image (אותה גרסה) מ-Docker Hub, ונתתי לו את השם המקורי. ההתקנה עצמה זהה למדריך.
> - ה-cluster של Docker Desktop מוריד images דרך מראה פנימי, שנכשל (שגיאה 500) על `quay.io` ועל `ghcr.io`. לכן הורדתי את ה-images קודם במחשב עם `docker pull`, ומשם ה-cluster מצא אותם.
> - NetFree מחליף את תעודת ה-HTTPS של GitHub בתעודה שלו, ו-Argo CD לא סמך עליה. רשמתי את הריפו ב-Argo CD עם `insecure: "true"` (Secret מסוג repository), רק לריפו הזה ורק ב-cluster המקומי.
> - באתר של Argo CD הפעלתי כניסה בלי סיסמה (`users.anonymous.enabled`), רק ב-cluster המקומי, כדי לצלם את המסכים.
> - את ה-SYNC הראשון הפעלתי בפקודה (`kubectl patch` עם `operation.sync`), שזה בדיוק מה שהכפתור באתר עושה.

## 1. למה ה-pipeline ב-GitHub לא יכול להריץ `helm upgrade` על ה-cluster שלי?

ה-pipeline רץ על מחשב של GitHub באינטרנט, וה-cluster שלי רץ על המחשב שלי, מאחורי הרשת הביתית. אין לו כתובת שאפשר להגיע אליה מבחוץ, ו-GitHub גם לא מחזיק את המפתחות (kubeconfig) שלו. לכן ב-GitOps ההתקנה נעשית בשיטת pull: Argo CD, שרץ בתוך ה-cluster, מושך את השינויים מ-Git, ואף אחד מבחוץ לא צריך גישה ל-cluster.

## 2. מה ההבדל בין Sync status ל-Health status? דוגמה למצב שהוא Synced וגם Degraded

Sync status עונה על השאלה "האם מה שרץ ב-cluster זהה למה שכתוב ב-Git" (Synced או OutOfSync). Health status עונה על השאלה "האם מה שרץ באמת עובד" (Healthy, Progressing, Degraded, Missing). דוגמה: ב-`values-registry.yaml` כתובה תגית של image שלא קיים ב-ghcr. Argo CD מתקין בדיוק את מה שכתוב, אז זה Synced, אבל ה-pod נתקע ב-`ImagePullBackOff`, אז זה Degraded.

## 3. למה `helm list -n shop` ריק, למרות ש-ShopList רץ?

`helm list` מציג רק התקנות שנעשו עם הפקודה `helm install`, כי Helm שומר את הרשומות שלו ב-Secrets מיוחדים. Argo CD משתמש ב-Helm רק כדי להפוך את ה-chart ל-YAML (כמו `helm template`), ואז מחיל את ה-YAML בעצמו. לכן אין release של Helm, ומי שמנהל את ShopList הוא ה-Application של Argo CD.

## 4. בד4 הרצתי `kubectl scale`, וזה חזר. מה היה קורה בלי `selfHeal`?

בלי `selfHeal`, Argo CD היה מזהה את ההבדל ומסמן את ה-Application כ-OutOfSync, אבל לא היה מתקן לבד. ארבעת ה-pods של stats היו נשארים, עד שמישהי הייתה לוחצת SYNC או עד ה-commit הבא ב-Git. עם `selfHeal`, כל שינוי ביד מוחזר תוך שניות למה שכתוב ב-Git.

## 5. למה חוזרים אחורה עם `git revert`, ולא עם `helm rollback` או הכפתור ב-Argo CD?

כי ב-GitOps, Git הוא מקור האמת. `git revert` יוצר commit חדש שמבטל את השינוי, וכך גם ב-Git וגם ב-cluster רשום אותו מצב, עם היסטוריה ברורה של מי חזר אחורה ומתי. `helm rollback` או ROLLBACK באתר משנים רק את ה-cluster: Git עדיין מצביע על הגרסה החדשה, ולכן עם סנכרון אוטומטי Argo CD היה מחזיר מיד את הגרסה שרצינו לבטל.

## 6. ה-job של deploy עושה push לריפו. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?

ה-push נעשה עם `GITHUB_TOKEN`, המפתח הזמני ש-GitHub נותן לכל ריצה. GitHub מוגדר כך שאירועים שנוצרו עם המפתח הזה לא מפעילים workflow חדש, בדיוק כדי למנוע לולאות. לכן ה-commit של `Deploy` לא מריץ שוב test, build ו-deploy.

## 7. למה ה-job של deploy צריך `needs: build`? מה היה קורה בלעדיו?

`needs: build` גורם ל-deploy לחכות עד ששלושת ה-images נבנו והועלו ל-ghcr. בלעדיו, deploy היה רץ במקביל, כותב ל-Git תגית של image שעוד לא קיים, ו-Argo CD היה מנסה להתקין אותו מיד. התוצאה: pods ב-`ImagePullBackOff`. וגם אם build נכשל, deploy היה כותב ל-Git גרסה שלא קיימת בכלל.

## 8. מישהי בצוות שואלת: "מה רץ עכשיו ב-cluster?". איך תעני, בלי `kubectl`?

אסתכל ב-Git: בקובץ `helm/shoplist/values-registry.yaml` כתובה התגית שרצה, וב-`git log` רואים את ה-commit האחרון בשם `Deploy <תגית>`, ומה השתנה בו. מכיוון ש-Argo CD מסנכרן אוטומטית ומציג Synced, מה שכתוב ב-Git הוא מה שרץ. אפשר גם לפתוח את האתר של Argo CD, שמראה את העץ, את התגית ואת ה-commit שאליו ה-Application מסונכרן.
