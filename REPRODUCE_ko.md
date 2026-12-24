# AIBOM-N 공개 원장 재현 절차서 (PUB1e)

이 절차서만 보고, 공개본 도구와 Hugging Face에서 받은 모델로 같은 결과를 다시 얻는 방법이다.

> 이 판의 원장은 2026-12-18부터 **운영 키**로 서명되어 있다. 원장 데이터는 미리보기(`pub1e-preview`)와 같고 서명 파일만 바뀌었다.
> - 운영 발급자 공개키: `24b60f0b9bb4d496dc3ca798cbb20fa2ad6c61b186cb02d3fe3835b088fbed81`
> - 폐기한 임시 발급자 공개키: `bd8c17c2348d965754c66044a80d9f85f6ab2e2ddc4b800bc4a3a0d0d5b61bfd`
> - 투명성 로그 운영자 공개키: `f208e053f820c69fc469bb0b9466b6946b099a3580ba7eeaf80a6d7ec9895e99`

## 1. 준비

```
python3 -m venv venv
venv/bin/pip install https://github.com/RealBrother-AGILAB/aibom-n/releases/download/v0.2.0.dev30/aibom_n-0.2.0.dev30-py3-none-any.whl
# 또는 코드 저장소를 받은 경우: venv/bin/pip install ./aibom-n   (공개본 0.2.0.dev30 이상)
```

모델은 아래 커밋 그대로 받는다. 커밋이 다르면 EXACT가 나오지 않는다.

```
huggingface-cli download <저장소> --revision <커밋> --local-dir models/<ID>
```

| ID | 저장소 | 커밋 | 비고 |
| --- | --- | --- | --- |
| M1 | Qwen/Qwen2.5-1.5B-Instruct | 989aa7980e4cf806f80c7fef2b1adb7bc71aa306 | 마스터 |
| M2 | Qwen/Qwen3-0.6B | c1899de289a04d12100db370d81485cdf75e47ca | 마스터 |
| M3 | HuggingFaceTB/SmolLM2-135M | 93efa2f097d58c2a74874c7e644dbc9b0cee75a2 | 마스터 |
| M4 | openai/gpt-oss-20b | 6cee5e81ee83917806bbde320786a8fb61efebee | 마스터. `--exclude "metal/*" "original/*"` |
| M5 | ibm-granite/granite-3.1-3b-a800m-base | d4dd87aa3a6c201bc374851d7d7ff4cf39a0b82a | 마스터. PUB1(dev12) 원장 그대로, 텐서 단위 |
| M6 | allenai/OLMoE-1B-7B-0924 | 6d84c48581ece794365f2b8e9cfb043c68ade9c5 | 마스터 |
| D1 | Qwen/Qwen2.5-1.5B-Instruct-AWQ | 3ecffa0ceb27851800f45519bab9c457a04405e1 | M1의 파생본 |
| D2 | Qwen/Qwen2.5-1.5B-Instruct-GPTQ-Int4 | 4f5a0e31008e2966e8f787964bcc4e1105e03dc3 | M1의 파생본 |
| D3 | Qwen/Qwen2.5-1.5B-Instruct-GPTQ-Int8 | a4d4d713148f198ad81770c44a6fb14426ce7479 | M1의 파생본 |
| D4 | Qwen/Qwen2.5-1.5B-Instruct-GGUF | 91cad51170dc346986eccefdc2dd33a9da36ead9 | M1의 파생본, 파일 qwen2.5-1.5b-instruct-q4_k_m.gguf |
| D5 | Qwen/Qwen3-0.6B-FP8 | e5be08033360965ceca7b0ffd72d521a51331ce0 | M2의 파생본 |

## 2. 마스터 검증

```
aibom-n verify models/M1 ledgers/M1.aibom --pubkey 24b60f0b9bb4d496dc3ca798cbb20fa2ad6c61b186cb02d3fe3835b088fbed81
```

기대 결과: `verdict EXACT`, `N compared, N bit-exact`(두 수가 같음), `parts same`.

## 3. 파생본 검증

파생본은 두 번 검증한다.

```
aibom-n verify models/D1 ledgers/M1.aibom --pubkey 24b60f0b9bb4d496dc3ca798cbb20fa2ad6c61b186cb02d3fe3835b088fbed81     # 마스터 대비
aibom-n verify models/D1 ledgers/D1.aibom --pubkey 24b60f0b9bb4d496dc3ca798cbb20fa2ad6c61b186cb02d3fe3835b088fbed81     # 자기 원장 대비
```

기대 결과: 마스터 대비 `verdict REQUANTIZED`, `0 mismatched`. 자기 원장 대비 `verdict EXACT`.
GGUF는 모델 폴더 대신 `.gguf` 파일 경로를 준다.

> 마스터 대비 기대 결과는 0.2.0.dev30보다 이전 판으로 얻은 것이고, dev30으로 다시 돌리지 않았다. dev30부터 `verify`는
> 다른 정밀도로 저장된 사본의 각 슬롯을 같은 층·같은 종류의 다른 슬롯과도 비교한다
> ([릴리스 설명](https://github.com/RealBrother-AGILAB/aibom-n/releases/tag/v0.2.0.dev30)). 자기 원장 대비 검증은 이 비교와 관계없다.

D1(AWQ)과 D4(GGUF)는 마스터 대비 결과에 두 줄이 더 나온다.

- `… matched only in canonical form`: 배율을 노름에 접어 넣은 슬롯이 정규형으로 일치했다는 뜻. D1 129,397개, D4 132,160개.
- `head  explicit copy of the tied output head`: 따로 저장된 출력 헤드가 입력 임베딩의 사본이라 새 부품이 아니라는 뜻. D4에는 `— tie flag from the master ledger`가 붙는다(GGUF에는 묶음 표시가 없어 마스터 원장의 기록을 씀).

## 4. 투명성 로그 검증

```
aibom-n log-verify ledgers/M1.aibom --log-pubkey f208e053f820c69fc469bb0b9466b6946b099a3580ba7eeaf80a6d7ec9895e99 --log log --rotation keys/key_rotation_20261218.json
aibom-n rotation-verify keys/key_rotation_20261218.json
```

기대 결과: `log OK`, 발급자 2개(임시 키, 운영 키), 발급자 변경은 두 키가 서명한 교체 기록으로 설명됨. 교체 기록은 `key rotation  OK`.

로그에는 32개 항목이 있다. 1~11번은 PUB1 원장, 12~21번은 다시 발급한 원장, 22~32번은 운영 키로 다시 서명한 원장이다. 옛 항목은 지우지 않는다.

## 5. 이 판에 없는 것

- 키 스케치 값과 시드(발급자 보관, 공개하지 않음)
- 기능 카드(Granite·OLMoE 지도를 다시 만든 뒤 PUB1b로 추가)
- Granite(M5) 재발급(가중치를 보관하지 않음. 뉴런 단위 분해도 아직 지원하지 않음)
- 공개 Rekor 등록(공개 직전에 결정)


## 6. gpt-oss-20b 원장 파일

`ledgers/M4.aibom/ledger.parquet`(153MB)은 GitHub 파일 한도(100MiB)를 넘어 저장소에 없다. 릴리스 `pub1e`의 `M4.ledger.parquet`를 받아 그 자리에 두고, sha256이 `a9a3e3aae96355c2d453a9f883f91b8a7689f58534e3104bfd545c25bc6cb0f7`인지 확인한다. 서명된 manifest에도 같은 값이 고정되어 있다.

## 7. 메모리

gpt-oss-20b(M4) 검증은 dev14에서 최대 6.17GB, dev15에서 4.83GB가 든다. GGUF(D4) 검증은 약 4.6GB, 나머지는 3GB 이하다.
