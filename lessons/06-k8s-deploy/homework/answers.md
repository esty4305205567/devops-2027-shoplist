- 1.
Compose נותן ל-images שם אוטומטי לפי שם התיקייה ושם השירות (docker-backend), ולכן הוא לא קבוע ולא בשליטתנו. בנינו את ה-images עם -t shoplist-backend:local כדי לקבל שם משלנו, שאפשר לכתוב בקובץ ה-YAML של ה-Deployment. בלי imagePullPolicy: Never, Kubernetes היה מנסה להוריד את ה-image מ-Docker Hub. ה-image קיים רק במחשב שלנו ולא שם, ולכן ה-pod היה נכשל עם ImagePullBackOff.

- 2.
Compose נותן ל-images שם אוטומטי לפי שם התיקייה ושם השירות (docker-backend), ולכן הוא לא קבוע ולא בשליטתנו. בנינו את ה-images עם -t shoplist-backend:local כדי לקבל שם משלנו, שאפשר לכתוב בקובץ ה-YAML של ה-Deployment. בלי imagePullPolicy: Never, Kubernetes היה מנסה להוריד את ה-image מ-Docker Hub. ה-image קיים רק במחשב שלנו ולא שם, ולכן ה-pod היה נכשל עם ImagePullBackOff.
- 3.
הקובץ postgres-pvc.yml אחראי. הוא מבקש אחסון קבוע שלא נמחק עם ה-pod, וה-pod החדש מתחבר לאותו אחסון.
הקובץ postgres-pvc.yml אחראי לכך. הוא מבקש אחסון קבוע שלא נמחק עם ה-pod, וה-pod החדש מתחבר לאותו אחסון. הפקודה שהייתה מוחקת את המוצרים: kubectl delete pvc postgres-pvc -n shoplist.
- 4.
אם ה-backend עולה לפני postgres, הוא לא מצליח להתחבר למסד הנתונים ונופל. Kubernetes ממשיך להרים אותו מחדש עד ש-postgres מוכן, ולכן אין צורך ב-depends_on. מה שדואג שהוא לא יקבל בקשות לפני שהוא מוכן הוא ה-readinessProbe: כל עוד הבדיקה נכשלת, ה-pod מסומן 0/1 וה-Service לא שולח אליו בקשות.
- 5.
אחרי ששיניתי את ה-selector ל-app: backnd, האפליקציה בדפדפן הפסיקה לקבל תשובות מה-backend. ה-pods של ה-backend לא נפלו, והם נשארו 1/1 Running, כי שיניתי רק את ה-Service ולא את ה-Deployment. kubectl get endpoints backend הציג רשימה ריקה (<none>), כי המדבקה ב-selector לא תאמה למדבקה app: backend שעל ה-pods, ולכן ה-Service לא מצא אף pod ולא היה לו לאן לשלוח בקשות. ה-Service נוצר בלי שגיאה, כי Kubernetes לא בודק שיש מאחוריו pods. אחרי שתיקנתי חזרה ל-app: backend ו-apply, ה-endpoints חזרו להציג כתובות והאפליקציה עבדה.
- 6.
משתני סביבה נקראים רק כשה-pod עולה, ולכן pod שכבר רץ ממשיך להחזיק את הערך הישן גם אחרי ש-apply עדכן את ה-ConfigMap. הפתרון: kubectl rollout restart deployment/backend -n shoplist, שמחליף את ה-pod בחדש שקורא את הערך העדכני.
- 7.
כתבתי shoplist 12 פעמים, פעם אחת בכל קובץ (בשדה namespace, ובקובץ namespace.yml בשדה name). כדי להריץ עותק שני ב-shoplist-test צריך לשנות את כל 12 הקבצים, כי השם כתוב ידנית בכל אחד
