import os
import json
import requests
from web3 import Web3
from eth_account import Account
from eth_account.messages import encode_defunct

# Настройки из env
provider_url = os.environ.get('PROVIDER')
private_key = os.environ.get('PRIVATE_KEY')
wallet_address = os.environ.get('WALLET_ADDRESS')

if not all([provider_url, private_key, wallet_address]):
    raise ValueError("Установи PROVIDER, PRIVATE_KEY и WALLET_ADDRESS в env vars!")

# Инициализация Web3
w3 = Web3(Web3.HTTPProvider(provider_url))
if not w3.is_connected():
    raise ValueError("Не удалось подключиться к RPC!")

account = Account.from_key(private_key)
assert account.address.lower() == wallet_address.lower(), "Адрес не совпадает с ключом!"

# Odos API base URL (mainnet)
ODOS_API = "https://api.odos.xyz/sor/1.1"

# Токены (mainnet адреса, ERC20)
USDC = "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48"  # input
DAI = "0x6B175474E89094C44Da98b954EedeAC495271d0F"   # output
CHAIN_ID = 1  # Ethereum mainnet

def get_quote(input_token, output_token, amount, slippage=0.005):
    """Получить quote от Odos"""
    url = f"{ODOS_API}/quote"
    payload = {
        "chainId": CHAIN_ID,
        "inputTokens": [{"tokenAddress": input_token, "amount": amount}],  # amount в wei
        "outputTokens": [{"tokenAddress": output_token, "proportion": 1}],
        "userAddr": wallet_address,
        "slippageLimitPercent": slippage * 100,  # e.g., 0.5
        "sourceBlacklist": [],  # Опционально: blacklist DEX
        "fee": {"enabled": False}  # Без реферал-фи
    }
    headers = {"Content-Type": "application/json"}
    
    response = requests.post(url, headers=headers, json=payload)
    response.raise_for_status()
    return response.json()

def build_swap_tx(quote_data):
    """Построить unsigned tx из quote"""
    url = f"{ODOS_API}/build"
    payload = {
        "chainId": CHAIN_ID,
        "inputTokens": quote_data["inputTokens"],
        "outputTokens": quote_data["outputTokens"],
        "userAddr": wallet_address,
        "sources": quote_data["sources"],
        "pathId": quote_data["pathId"],
        "components": quote_data["components"],
        "simulationResult": quote_data.get("simulationResult")
    }
    headers = {"Content-Type": "application/json"}
    
    response = requests.post(url, headers=headers, json=payload)
    response.raise_for_status()
    return response.json()

def sign_and_send_tx(unsigned_tx):
    """Подписать и отправить tx"""
    tx = {
        "to": unsigned_tx["to"],
        "data": unsigned_tx["data"],
        "value": unsigned_tx["value"],
        "gas": unsigned_tx["gas"],
        "gasPrice": unsigned_tx["gasPrice"],
        "nonce": w3.eth.get_transaction_count(wallet_address),
        "chainId": CHAIN_ID,
        "type": 2  # EIP-1559, если нужно
    }
    
    # Подпись
    signed_tx = w3.eth.account.sign_transaction(tx, private_key)
    
    # Отправка
    tx_hash = w3.eth.send_raw_transaction(signed_tx.rawTransaction)
    print(f"Tx отправлена! Hash: {tx_hash.hex()}")
    return tx_hash.hex()

def get_balance(token_address):
    """Баланс токена (упрощённо, для ETH или ERC20)"""
    if token_address.lower() == "0x0000000000000000000000000000000000000000":
        balance = w3.eth.get_balance(wallet_address)
        return w3.from_wei(balance, 'ether')
    else:
        # Для ERC20: вызов balanceOf (нужен ABI, упрощённо)
        contract = w3.eth.contract(address=token_address, abi=[
            {"constant": True, "inputs": [{"name": "_owner", "type": "address"}], "name": "balanceOf", "outputs": [{"name": "balance", "type": "uint256"}], "type": "function"}
        ])
        balance = contract.functions.balanceOf(wallet_address).call()
        decimals = 6 if 'usdc' in token_address.lower() else 18  # USDC=6, DAI=18
        return balance / 10**decimals

if __name__ == "__main__":
    print("Подключение к Odos...")
    print(f"Кошелёк: {wallet_address}")
    
    # Сумма: 1 USDC (6 decimals = 1e6 wei)
    amount_wei = 1_000_000
    
    usdc_balance = get_balance(USDC)
    print(f"Баланс USDC: {usdc_balance}")
    
    if usdc_balance < 1:
        print("Недостаточно USDC!")
        exit(1)
    
    # Получаем quote
    print("Запрос quote...")
    quote = get_quote(USDC, DAI, amount_wei, slippage=0.005)
    print(f"Ожидаемый output: ~{quote['output'][0]['amount'] / 1e18} DAI")
    
    # Строим tx
    print("Строим tx...")
    swap_data = build_swap_tx(quote)
    
    # Отправляем
    print("Отправляем свап...")
    tx_hash = sign_and_send_tx(swap_data['transaction'])
    
    # Проверка после (жди confirm)
    print(f"Проверь tx: https://etherscan.io/tx/{tx_hash}")
    dai_balance_after = get_balance(DAI)
    print(f"Новый баланс DAI: {dai_balance_after}")
