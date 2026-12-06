# Ex.No: 10  Implementation of 2D Game - Star Dodger 2D
### DATE: 04/12/2026                                                                    
### REGISTER NUMBER : 212225240101
### AIM: 
To develop a 2D arcade game (Star Dodger 2D) in Unity.
### Algorithm:

1. Create a new 2D project in Unity (6000.6.5f1) and set up the main orthographic camera and GameManager object in the scene.
2. Procedurally generate 2D sprites (player ship, falling meteors, collectible stars, shield orbs, and background starfield) at runtime using Texture2D.
3. Implement horizontal player movement with speed boost, screen-boundary clamping, banking tilt, and temporary invulnerability frames using Rigidbody2D.
4. Implement a dynamic spawner in GameManager that spawns meteors, stars, and shield power-ups at random horizontal positions with progressively increasing speed and spawn rate over time.
5. Detect 2D trigger collisions between the player and falling objects:
    Star: Increment score by 10 points.
    Shield: Activate a one-hit protective shield and increment score by 25 points.
    Meteor: Absorb hit if shielded; otherwise decrement lives and trigger Game Over when lives reach 0.
    Persist the highest score using PlayerPrefs and render the Title, HUD (Score, Best, Lives), Pause, and Game Over screens via OnGUI.
6. Run and test the game in the Unity Editor.
 
### Program:

**PlayerController.cs**
```csharp
using UnityEngine;
#if ENABLE_INPUT_SYSTEM
using UnityEngine.InputSystem;
#endif

namespace StarDodger
{
    [RequireComponent(typeof(Rigidbody2D), typeof(Collider2D), typeof(SpriteRenderer))]
    public class PlayerController : MonoBehaviour
    {
        public float moveSpeed = 9f;
        public float boostMultiplier = 1.55f;
        public float horizontalLimit = 7.8f;

        private Rigidbody2D rb;
        private SpriteRenderer sr;
        private GameObject shieldRing;
        private float invulnerableTimer;
        private bool hasShield;

        private void Awake()
        {
            rb = GetComponent<Rigidbody2D>();
            rb.gravityScale = 0f;
            rb.constraints = RigidbodyConstraints2D.FreezePositionY | RigidbodyConstraints2D.FreezeRotation;
            sr = GetComponent<SpriteRenderer>();
            CreateShieldVisual();
        }

        private void CreateShieldVisual()
        {
            shieldRing = new GameObject("ShieldRing");
            shieldRing.transform.SetParent(transform, false);
            shieldRing.transform.localScale = Vector3.one * 1.45f;

            var ringSr = shieldRing.AddComponent<SpriteRenderer>();
            ringSr.sprite = SpriteFactory.CreateCircleSprite(
                new Color(0.2f, 0.9f, 1f, 0.18f),
                new Color(0.3f, 0.95f, 1f, 0.85f)
            );
            ringSr.sortingOrder = 2;
            shieldRing.SetActive(false);
        }

        private void Update()
        {
            if (GameManager.Instance == null || !GameManager.Instance.IsPlaying)
            {
                rb.linearVelocity = Vector2.zero;
                return;
            }

            float inputX = ReadHorizontalInput();
            bool boosting = ReadBoostInput();

            float speed = moveSpeed * (boosting ? boostMultiplier : 1f);
            rb.linearVelocity = new Vector2(inputX * speed, 0f);

            Vector3 pos = transform.position;
            pos.x = Mathf.Clamp(pos.x, -horizontalLimit, horizontalLimit);
            transform.position = pos;

            float targetAngle = -inputX * 16f;
            transform.rotation = Quaternion.Lerp(transform.rotation, Quaternion.Euler(0f, 0f, targetAngle), Time.deltaTime * 12f);

            if (invulnerableTimer > 0f)
            {
                invulnerableTimer -= Time.deltaTime;
                sr.enabled = Mathf.FloorToInt(invulnerableTimer * 16f) % 2 == 0;
            }
            else
            {
                sr.enabled = true;
            }
        }

        public void GrantShield()
        {
            hasShield = true;
            if (shieldRing != null) shieldRing.SetActive(true);
        }

        public bool TakeHit()
        {
            if (invulnerableTimer > 0f) return false;
            if (hasShield)
            {
                hasShield = false;
                if (shieldRing != null) shieldRing.SetActive(false);
                invulnerableTimer = 0.8f;
                return false;
            }
            invulnerableTimer = 1.4f;
            return true;
        }

        public void ResetPlayer()
        {
            transform.position = new Vector3(0f, -3.7f, 0f);
            transform.rotation = Quaternion.identity;
            rb.linearVelocity = Vector2.zero;
            hasShield = false;
            invulnerableTimer = 0f;
            sr.enabled = true;
            if (shieldRing != null) shieldRing.SetActive(false);
        }

        private float ReadHorizontalInput()
        {
            float val = 0f;
#if ENABLE_INPUT_SYSTEM
            var kb = Keyboard.current;
            if (kb != null)
            {
                if (kb.leftArrowKey.isPressed || kb.aKey.isPressed) val -= 1f;
                if (kb.rightArrowKey.isPressed || kb.dKey.isPressed) val += 1f;
            }
#else
            val = Input.GetAxisRaw("Horizontal");
#endif
            return val;
        }

        private bool ReadBoostInput()
        {
#if ENABLE_INPUT_SYSTEM
            var kb = Keyboard.current;
            return kb != null && (kb.leftShiftKey.isPressed || kb.rightShiftKey.isPressed);
#else
            return Input.GetKey(KeyCode.LeftShift) || Input.GetKey(KeyCode.RightShift);
#endif
        }
    }
}
```
**FallingObject.cs**

```C#
using UnityEngine;

namespace StarDodger
{
    public enum FallingType { Meteor, Star, Shield }

    [RequireComponent(typeof(Rigidbody2D), typeof(CircleCollider2D))]
    public class FallingObject : MonoBehaviour
    {
        public FallingType objectType;
        public float fallSpeed = 4.5f;
        public float spinSpeed = 120f;

        private Rigidbody2D rb;

        private void Awake()
        {
            rb = GetComponent<Rigidbody2D>();
            rb.gravityScale = 0f;
            GetComponent<CircleCollider2D>().isTrigger = true;
        }

        private void Update()
        {
            if (GameManager.Instance == null || !GameManager.Instance.IsPlaying)
            {
                rb.linearVelocity = Vector2.zero;
                return;
            }

            rb.linearVelocity = Vector2.down * fallSpeed;
            transform.Rotate(0f, 0f, spinSpeed * Time.deltaTime);

            if (transform.position.y < -6.5f)
                Destroy(gameObject);
        }

        private void OnTriggerEnter2D(Collider2D other)
        {
            if (GameManager.Instance == null || !GameManager.Instance.IsPlaying) return;
            var player = other.GetComponent<PlayerController>();
            if (player == null) return;

            switch (objectType)
            {
                case FallingType.Star:
                    GameManager.Instance.AddScore(10);
                    break;
                case FallingType.Shield:
                    player.GrantShield();
                    GameManager.Instance.AddScore(25);
                    break;
                case FallingType.Meteor:
                    if (player.TakeHit())
                        GameManager.Instance.LoseLife();
                    break;
            }

            Destroy(gameObject);
        }
    }
}
```
**GameManager.cs**

```C#
using UnityEngine;
#if ENABLE_INPUT_SYSTEM
using UnityEngine.InputSystem;
#endif

namespace StarDodger
{
    public class GameManager : MonoBehaviour
    {
        public static GameManager Instance { get; private set; }
        public bool IsPlaying => state == GameState.Playing;

        private enum GameState { Title, Playing, Paused, GameOver }
        private GameState state = GameState.Title;

        private PlayerController player;
        private Sprite shipSprite, starSprite, meteorSprite, shieldSprite;

        private int score, highScore, lives = 3;
        private float elapsedPlayTime, spawnTimer;

        private GUIStyle titleStyle, hudStyle, subStyle;
        private bool stylesInitialized;

        private void Awake()
        {
            if (Instance != null && Instance != this) { Destroy(gameObject); return; }
            Instance = this;
            highScore = PlayerPrefs.GetInt("StarDodger_HighScore", 0);

            shipSprite = SpriteFactory.CreateShipSprite();
            starSprite = SpriteFactory.CreateStarSprite();
            meteorSprite = SpriteFactory.CreateMeteorSprite();
            shieldSprite = SpriteFactory.CreateCircleSprite(
                new Color(0.25f, 0.92f, 1f, 0.95f),
                new Color(0.85f, 0.98f, 1f, 1f)
            );
        }

        private void Start()
        {
            SpawnStarfieldBackground();
            SpawnPlayer();
        }

        private void Update()
        {
            if (PressedStartOrRestart() && (state == GameState.Title || state == GameState.GameOver))
                StartNewGame();

            if (PressedPause())
            {
                if (state == GameState.Playing) state = GameState.Paused;
                else if (state == GameState.Paused) state = GameState.Playing;
            }

            if (state != GameState.Playing) return;

            elapsedPlayTime += Time.deltaTime;
            spawnTimer -= Time.deltaTime;

            if (spawnTimer <= 0f)
            {
                SpawnWaveObject();
                float difficulty = Mathf.Clamp01(elapsedPlayTime / 75f);
                spawnTimer = Mathf.Lerp(0.75f, 0.28f, difficulty);
            }
        }

        private void SpawnStarfieldBackground()
        {
            Sprite dotSprite = SpriteFactory.CreateCircleSprite(Color.white, Color.white, 16);
            GameObject bgRoot = new GameObject("Starfield");
            for (int i = 0; i < 65; i++)
            {
                GameObject star = new GameObject("BgStar");
                star.transform.SetParent(bgRoot.transform);
                star.transform.position = new Vector3(Random.Range(-9.5f, 9.5f), Random.Range(-5.5f, 5.5f), 5f);
                star.transform.localScale = Vector3.one * Random.Range(0.05f, 0.14f);
                var sr = star.AddComponent<SpriteRenderer>();
                sr.sprite = dotSprite;
                sr.color = new Color(1f, 1f, 1f, Random.Range(0.18f, 0.65f));
                sr.sortingOrder = -10;
            }
        }

        private void SpawnPlayer()
        {
            GameObject pObj = new GameObject("PlayerShip");
            pObj.transform.position = new Vector3(0f, -3.7f, 0f);
            pObj.transform.localScale = Vector3.one * 0.9f;
            var sr = pObj.AddComponent<SpriteRenderer>();
            sr.sprite = shipSprite;
            sr.sortingOrder = 1;
            pObj.AddComponent<CircleCollider2D>().radius = 0.36f;
            pObj.AddComponent<Rigidbody2D>();
            player = pObj.AddComponent<PlayerController>();
        }

        public void StartNewGame()
        {
            foreach (var obj in FindObjectsByType<FallingObject>(FindObjectsSortMode.None))
                Destroy(obj.gameObject);

            score = 0;
            lives = 3;
            elapsedPlayTime = 0f;
            spawnTimer = 0.4f;
            player.ResetPlayer();
            state = GameState.Playing;
        }

        private void SpawnWaveObject()
        {
            float roll = Random.value;
            FallingType type = roll < 0.62f ? FallingType.Meteor : roll < 0.94f ? FallingType.Star : FallingType.Shield;

            GameObject go = new GameObject(type.ToString());
            go.transform.position = new Vector3(Random.Range(-7.6f, 7.6f), 5.8f, 0f);

            var sr = go.AddComponent<SpriteRenderer>();
            var col = go.AddComponent<CircleCollider2D>();
            var fo = go.AddComponent<FallingObject>();
            fo.objectType = type;

            float speedBoost = 1f + Mathf.Min(elapsedPlayTime * 0.025f, 1.8f);

            switch (type)
            {
                case FallingType.Meteor:
                    sr.sprite = meteorSprite;
                    go.transform.localScale = Vector3.one * Random.Range(0.65f, 1.15f);
                    col.radius = 0.4f;
                    fo.fallSpeed = Random.Range(3.8f, 6.2f) * speedBoost;
                    fo.spinSpeed = Random.Range(-160f, 160f);
                    break;
                case FallingType.Star:
                    sr.sprite = starSprite;
                    go.transform.localScale = Vector3.one * 0.65f;
                    col.radius = 0.42f;
                    fo.fallSpeed = Random.Range(3.2f, 4.8f) * speedBoost;
                    fo.spinSpeed = 90f;
                    break;
                case FallingType.Shield:
                    sr.sprite = shieldSprite;
                    go.transform.localScale = Vector3.one * 0.55f;
                    col.radius = 0.42f;
                    fo.fallSpeed = 3.6f * speedBoost;
                    fo.spinSpeed = 0f;
                    break;
            }
        }

        public void AddScore(int points)
        {
            score += points;
            if (score > highScore)
            {
                highScore = score;
                PlayerPrefs.SetInt("StarDodger_HighScore", highScore);
            }
        }

        public void LoseLife()
        {
            lives--;
            if (lives <= 0) { lives = 0; state = GameState.GameOver; }
        }

        private bool PressedStartOrRestart()
        {
#if ENABLE_INPUT_SYSTEM
            var kb = Keyboard.current;
            return kb != null && (kb.spaceKey.wasPressedThisFrame || kb.enterKey.wasPressedThisFrame || kb.rKey.wasPressedThisFrame);
#else
            return Input.GetKeyDown(KeyCode.Space) || Input.GetKeyDown(KeyCode.Return) || Input.GetKeyDown(KeyCode.R);
#endif
        }

        private bool PressedPause()
        {
#if ENABLE_INPUT_SYSTEM
            var kb = Keyboard.current;
            return kb != null && (kb.pKey.wasPressedThisFrame || kb.escapeKey.wasPressedThisFrame);
#else
            return Input.GetKeyDown(KeyCode.P) || Input.GetKeyDown(KeyCode.Escape);
#endif
        }

        private void InitStyles()
        {
            if (stylesInitialized) return;
            titleStyle = new GUIStyle(GUI.skin.label) { fontSize = 42, fontStyle = FontStyle.Bold, alignment = TextAnchor.MiddleCenter };
            titleStyle.normal.textColor = new Color(0.95f, 0.97f, 1f);
            subStyle = new GUIStyle(GUI.skin.label) { fontSize = 18, alignment = TextAnchor.MiddleCenter };
            subStyle.normal.textColor = new Color(0.75f, 0.85f, 0.95f);
            hudStyle = new GUIStyle(GUI.skin.label) { fontSize = 20, fontStyle = FontStyle.Bold };
            hudStyle.normal.textColor = Color.white;
            stylesInitialized = true;
        }

        private void OnGUI()
        {
            InitStyles();
            GUI.Label(new Rect(20, 14, 240, 32), $"SCORE: {score}", hudStyle);
            GUI.Label(new Rect(Screen.width * 0.5f - 100, 14, 200, 32), $"BEST: {highScore}", hudStyle);
            GUI.Label(new Rect(Screen.width - 150, 14, 130, 32), $"LIVES: {lives}", hudStyle);

            if (state == GameState.Title)
            {
                GUI.Label(new Rect(0, Screen.height * 0.32f, Screen.width, 60), "STAR DODGER 2D", titleStyle);
                GUI.Label(new Rect(0, Screen.height * 0.44f, Screen.width, 80),
                    "Move: A/D or Arrow Keys  |  Boost: Shift  |  Pause: P\nCollect Gold Stars & Blue Shields — Dodge Red Meteors\n\nPress SPACE or ENTER to Play", subStyle);
            }
            else if (state == GameState.Paused)
            {
                GUI.Label(new Rect(0, Screen.height * 0.4f, Screen.width, 60), "PAUSED", titleStyle);
                GUI.Label(new Rect(0, Screen.height * 0.5f, Screen.width, 40), "Press P or ESC to Resume", subStyle);
            }
            else if (state == GameState.GameOver)
            {
                GUI.Label(new Rect(0, Screen.height * 0.34f, Screen.width, 60), "GAME OVER", titleStyle);
                GUI.Label(new Rect(0, Screen.height * 0.46f, Screen.width, 60),
                    $"Final Score: {score}   |   High Score: {highScore}\nPress SPACE or R to Play Again", subStyle);
            }
        }
    }
}
```
### Output:
Initial Screen:
<img width="1917" height="991" alt="image" src="https://github.com/user-attachments/assets/dce23b12-c705-4e44-8475-1aaf5040904d" />
Gameplay Screen:
<img width="1915" height="982" alt="image" src="https://github.com/user-attachments/assets/1f2d437f-2d5d-46b4-9954-750a6c0f280e" />

End Screen:
<img width="1916" height="992" alt="image" src="https://github.com/user-attachments/assets/2526e5d9-def9-421d-9806-cee4a720e548" />

### Result:
Thus the game was developed using Unity and adopted Procedural Content Generation (PCG) and dynamic difficulty scaling AI technology.
