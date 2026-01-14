[DetectieEmotii (1).py](https://github.com/user-attachments/files/24611642/DetectieEmotii.1.py)
from deepface import DeepFace
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    try:
        # DeepFace face detecția și analiza într-un singur pas
        results = DeepFace.analyze(frame, actions=['emotion'], enforce_detection=False)
        # Afișează rezultatul pe consolă pentru test
        print(results[0]['dominant_emotion'])
    except:
        pass

    cv2.imshow('Video', frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
