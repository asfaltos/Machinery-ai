ASFALT OS Machinery AI v0.2
Python 3.11+. Instalace: pip install -r requirements.txt
Nastavte proměnné prostředí APP_PASSWORD (silné heslo), OPENAI_API_KEY a volitelně OPENAI_MODEL.
Lokální start: python app.py ; otevřete http://127.0.0.1:8000 ; uživatel asfalt.
Hosting: soukromá Python služba s HTTPS, start gunicorn app:app. Nikdy nezveřejňujte API klíč. Zatím jeden sdílený účet, bez historie a bez individuálních rolí. Vyhledávání je základní podle slov, ne plnohodnotné sémantické RAG. Katalog obsahuje text, nikoli výkresy. Ověřte oprávnění k použití dokumentace na externích službách. API je placené. 
