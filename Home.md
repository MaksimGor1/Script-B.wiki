Welcome to the Script-B wiki!
import binance
from web3 import Web3

#client = binance.Client(api_key='your_api_key', api_secret='your_api_secret')


w3 = Web3(Web3.HTTPProvider('https://mainnet.infura.io/v3/your_project_id'))


address1 = '0x12345...'
address2 = '0x67890...'


amount = 1.0


tx1 = client.withdraw('ETH', address1, amount)


w3.eth.waitForTransactionReceipt(tx1['txId'])

tx2 = client.withdraw('ETH', address2, amount)


w3.eth.waitForTransactionReceipt(tx2['txId'])