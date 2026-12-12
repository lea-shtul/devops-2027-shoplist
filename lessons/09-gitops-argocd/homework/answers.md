תשובות לשאלות שב שיעור 9 - GitOps

1:
ה pipline  לא יכול להריץ helm upgrade על ה cluster שלי מכייוןן שהקלסטר רץ על המחשב שלי מקומי , וה פipeline רץ בשרתים של גיטהב , אז ברור שהוא לא יכול לגשת ל cluster על הלפטופ שלי

2:
 Sync status  בודק האם מה שיש לי בגיט זה מה שרץ לי על ה cluster?
ה  health status בודק האם הפודים שעלו זמינים? האם מה שרץ עובד?
דוגמא ל Synced + Degraded  שקרה לי בזמן שעשיתי שב:
 ה values-registry.yaml  לא הכיל tag ולכן בזמן ההתקנה הHELM לקח את הערך TAG מה VALUES.YAML ששמה הערך הוא local ,והרי ה images שלנו שמור ב ghcr.io , ‏Argo החיל בדיוק את מה שכתוב בGit, ולכן Synced, אבל ה pods נתקעו על ImagePullBackOff, ולכן Degraded

3:
כי Argo לא עושה helm install,  הוא משתמש בHelm  רק בשביל helm template, כלומר רק כדי לקבל את ה-YAML מה-chart, ואז הוא מחיל אותו לבד. Helm לא התקין כלום בעצמו, אז אין release ו-helm list ריק. מי שעוקב אחרי ההתקנה זה Argo, ורואים את זה אצלו ב-History 

4:
בלי selfHeal השינוי היה נשאר, כלומר stats היה נשאר עם 4 pods למרות שבGit כתוב 2. Argo כן היה רואה שיש הבדל ומראה OutOfSync, אבל לא היה מתקן לבד. זה היה מסתדר רק אם מישהו לוחץ Sync או כשנכנס commit חדש ל-Git

5:
כי Git הוא מקור האמת היחיד למה שרץ בקלסטר, אם עושים helm rollback או לוחצים על כפתור Rollback ב-Argo, משנים רק את ה-cluster, אבלב Git עדיין כתובה הגרסה החדשה,  אז selfHeal פשוט מחזיר אותה תוך כמה שניות . עם git revert הביטול נכנס ל-Git כ-commit חדש, אז Argo מסנכרן אליו, ויש גם תיעוד בהיסטוריה של מה בוטל ומתי..

6:
ה CI רץ על כל push ל-main, והdeploy בעצמו עושה push, אז לכאורההה זה אמור להיכנס ללולאה.  אבלל זה לא קורה כי הdeploy עושה push עם ה GITHUB_TOKEN, המפתח הזמני ש-GitHub נותן ל-pipeline, ו-GitHub פשוט מאד לא מריץ workflow חדש על push שנעשה איתו, -ה commit  של ה  Deploy נכנס ל-Git ו-Argo רואה אותו, אבל ה-CI לא רץ שוב…

7:
בלי needs ה deploy רץ במקביל ל-build ולא מחכה לו, אז הוא יכול לכתוב ל  Git tag חדש לפני שה-image בכלל עלה ל ghcr. 
argo ינסה להוריד image שלא קיים, וה-pods ייתקעו על ImagePullBackOff. 

8:
הייתי שולחת אותה ישירות ל github כל עוד ה argo מראה  synce , כי מה שרץ בקלסטר זה מה שיש בגיט



