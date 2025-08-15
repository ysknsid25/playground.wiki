| Grant Type                         | イメージ・特徴・PKCE補足 |
|-----------------------------------|-------------------------|
| **Authorization Code Grant + PKCE** (推奨) | お客さんが引換券を渡す<br>店員（クライアント）は裏の金庫で景品（トークン）を受け取る<br>**PKCE**：引換券に秘密のスタンプを付け、盗まれても景品を取れない仕組み |
| **Implicit Grant**                 | お客さんがその場で景品を受け取る<br>（フロントに直接トークンが渡る）<br>PKCE不要・安全性低い、非推奨 |
| **Client Credentials Grant**       | 店員が社員証を見せて倉庫から景品を取る<br>ユーザーなし、サーバー間通信用<br>PKCE不要・認可コードもなし |
| **Resource Owner Password Grant**  | お客さんが鍵（パスワード）を店員に預けて、店員が景品を取る<br>信頼できるクライアント限定<br>PKCE不要・認可コードもなし |
| **Refresh Token**                  | 期限切れトークンの交換用<br>（景品の再発行） |

# どうやって認可コード横取りするん？

<img width="851" height="691" alt="image" src="https://github.com/user-attachments/assets/576d5b59-36d5-409a-8f75-a087b4ac3094" />

①でリクエストを行ったアプリと、④でTokenリクエストを行うアプリの検証を行えていないから。

# PKCE

<img width="786" height="692" alt="image" src="https://github.com/user-attachments/assets/e626167c-5376-4bcc-93ff-eeb931ea6c44" />

# Hashの元の値を悪意あるアプリは知ることができないから、認可コードを横取りできない

<img width="936" height="691" alt="image" src="https://github.com/user-attachments/assets/18ffa3b5-1ce4-4c8c-a989-79bb491e84ce" />

# CSRF対策としてのStateとPKCEの違い

<img width="826" height="1497" alt="image" src="https://github.com/user-attachments/assets/2a95a3d4-25db-4075-a98f-77dc83648d92" />

stateの場合、認可後のリダイレクトエンドポイントでクライアントが受け取った「state」を、クライアント側で検証。
対して、PKCEはトークンリクエストで認可コード共に「code_challenge」を送り、認可サーバ側で値の検証。