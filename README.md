# bas1ttr
0x35Ab7Ad4969E3eeE69B697cB26237E24EB2275Ab
import time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 25

MIN_CLUSTER_SIZE = 5
MIN_CLUSTER_SCORE = 3

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Detecting funder clusters...\n")

    last_block = w3.eth.block_number

    first_funder = {}

    funder_wallets = defaultdict(set)

    cluster_scores = defaultdict(int)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })

                token_participants = defaultdict(set)

                for log in logs:

                    token = log["address"]

                    sender = decode_address(
                        log["topics"][1]
                    )

                    receiver = decode_address(
                        log["topics"][2]
                    )

                    if (
                        sender != ZERO
                        and receiver != ZERO
                    ):

                        if receiver not in first_funder:

                            first_funder[receiver] = sender

                            funder_wallets[sender].add(
                                receiver
                            )

                    if sender != ZERO:
                        token_participants[token].add(
                            sender
                        )

                    if receiver != ZERO:
                        token_participants[token].add(
                            receiver
                        )

                for token, wallets in token_participants.items():

                    funder_counts = defaultdict(int)

                    for wallet in wallets:

                        funder = first_funder.get(wallet)

                        if funder:
                            funder_counts[funder] += 1

                    for funder, count in funder_counts.items():

                        if count >= MIN_CLUSTER_SIZE:

                            cluster_scores[funder] += 1

                print(
                    f"\nBlocks "
                    f"{current_block - WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )

                for funder, score in cluster_scores.items():

                    if score >= MIN_CLUSTER_SCORE:

                        print("🕸️ Funder Cluster")
                        print("Funder:", funder)
                        print("Score:", score)
                        print(
                            "Wallets:",
                            len(funder_wallets[funder])
                        )
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
