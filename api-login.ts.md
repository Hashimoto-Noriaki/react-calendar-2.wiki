```api/login.ts
import { LoginInfoType, LoginReturnType } from '../types/login'

export const login = (info: LoginInfoType) :  LoginReturnType => {
    try {
        const { email, password } = info
        if(email === "pochi@example.com" && password === "pochi") {
            return { id:1, name:"ポチ"}
        } else {
            throw new Error("ログインに失敗");
        }
    } catch(error) {
        console.error("ログイン失敗", error.message)
        return null;
    }
}
```