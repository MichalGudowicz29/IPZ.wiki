
Ustalone endpointy: 
1. POST /api/frames/analyze - Przyjmuje pojedyncza klatke i zwraca analize + zapisuje do bazy
```json 
Request:
{
  "frame_image": "base64_encoded_image",
  "timestamp": 1234.56,
  "camera_id": "beach_cam_01"
}

Response:
{
  "frame_id": "uuid",
  "is_crowded": true,
  "confidence": 0.85,
  "timestamp": 1234.56,
  "analyzed_at": "2026-01-28T10:30:00Z"
}
```
  2. GET /api/status/current - Pobiera aktualny status plaży 
  ```json
  Response:
{
  "camera_id": "beach_cam_01",
  "is_crowded": true,
  "crowd_level": "high",
  "last_updated": "2026-01-28T10:30:00Z",
  "based_on_frames": 10,
  "time_window_minutes": 5
}
  ```
  3. GET /api/history - pobiera historie 
  ```json
Response:
{
  "data": [
    {
      "timestamp": "2026-01-28T10:00:00Z",
      "is_crowded": false,
      "crowd_level": "low"
    },
    ...
  ],
  "total": 120
}
  ```



skrypt wysyla postem do backendu klatki, frontend bierze aktualny stan plazy getem, mozliwosc zrocenia historii 

- 1 Filmik główny który będzie symulował przepływ realnych danych 
- Kilka krótkich filmików, pojedynczych klatek, które można wrzucić celem walidacji wyników 
- Front end który będzie wyświetlał Filmik, oraz stan, główny filmik można zmontować tak aby zmieniał stany, raz jest zatłoczony, po 15 sekundach jest pusty, etc etc 


Na kolejny lab, przygotować kompletny flowchart systemu, omówić dalsze kroki.