Welcome to the memo wiki!
① 認証情報が保存されているか確認
git config --global credential.helper

② GitHub ユーザーを確認
git config --global user.name
git config --global user.email

③ 保存済み認証情報を削除
printf "protocol=https\nhost=github.com\n" | git credential reject

rm ~/.git-credentials