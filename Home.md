Get 127.0.0.1:8000/display : zeigt bisher aktuelle Frage an, wenn es keine Frage gibt, Fehler

Post 127.0.0.1:8000/questions/load : mit raw text, lädt Fragen

Get 127.0.0.1:8000/questions/current : gibt aktuelle Frage aus

Get 127.0.0.1:8000/questions/next : wählt die nächste Frage aus

Post 127.0.0.1:8000/groups/new : mit Json erstellt Gruppe mit den dazugesendeten Namen

Get 127.0.0.1:8000/groups/get : gibt alle Gruppen mit Punkten aus

Post 127.0.0.1:8000/groups/points:set : Setzt die die Punkte einer Gruppe fest. Json Datei im Format:      
{"name": "name_here","number":"number_here"}


Get 127.0.0.1:8000//display/event Events?

Get 127.0.0.1:8000//display/send_event/<text> : sendet Event?