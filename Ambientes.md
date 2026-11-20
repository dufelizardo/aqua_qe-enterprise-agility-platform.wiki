# Ambientes

Acessíveis de qualquer aparelho conectado à rede de casa (nomes anunciados por mDNS).

| Ambiente | Endereço | Branch | Acesso | Situação |
|---|---|---|---|---|
| Desenvolvimento | http://aquaqe-dev.local | `developer` | Sem senha: entra como persona de teste; troque a persona no menu do avatar. | No ar desde 2026-11-20 |
| Produção | http://aquaqe.local | `main` | Login com usuário e senha do Keycloak (realm `aquaqe-prod`), com "Lembrar-me". | Adiado: falta memória no servidor |
| Identidade | http://aquaqe-auth.local/admin | `main` | Console do Keycloak, para administrar os usuários da produção. | Adiado, junto com a produção |

Se um aparelho não abrir os nomes `.local`, veja os limites e a alternativa pelo arquivo `hosts` em [Operação, seção 2](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/OPERACAO.md#2-nomes-na-rede-mdns).

A configuração dos ambientes no servidor está em [Operação, seções 4 e 5](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/OPERACAO.md#4-configuração-única-no-github).
