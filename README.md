import os
from web3 import Web3
from collections import defaultdict

RPC_URL = os.getenv("ETH_RPC_URL", "https://ethereum-rpc.publicnode.com")
GOVERNANCE = os.getenv("GOVERNANCE_ADDRESS", "")

w3 = Web3(Web3.HTTPProvider(RPC_URL))

ABI = [
    {
        "anonymous": False,
        "inputs": [
            {"indexed": True, "name": "voter", "type": "address"},
            {"indexed": True, "name": "proposalId", "type": "uint256"},
            {"indexed": False, "name": "support", "type": "uint8"},
            {"indexed": False, "name": "weight", "type": "uint256"},
            {"indexed": False, "name": "reason", "type": "string"}
        ],
        "name": "VoteCast",
        "type": "event"
    }
]

def analyze_votes(contract_address, from_block, to_block):
    contract = w3.eth.contract(
        address=Web3.to_checksum_address(contract_address),
        abi=ABI
    )

    events = contract.events.VoteCast.get_logs(
        from_block=from_block,
        to_block=to_block
    )

    proposals = defaultdict(lambda: {
        "for": 0,
        "against": 0,
        "abstain": 0,
        "voters": set(),
        "votes": 0
    })

    for event in events:
        args = event["args"]
        proposal_id = args["proposalId"]
        support = args["support"]
        weight = args["weight"]

        proposal = proposals[proposal_id]
        proposal["votes"] += 1
        proposal["voters"].add(args["voter"].lower())

        if support == 0:
            proposal["against"] += weight
        elif support == 1:
            proposal["for"] += weight
        elif support == 2:
            proposal["abstain"] += weight

    print("\nDAO GOVERNANCE REPORT")
    print("=" * 45)

    for proposal_id, data in sorted(proposals.items()):
        total = data["for"] + data["against"] + data["abstain"]

        print(f"\nProposal ID: {proposal_id}")
        print(f"Unique voters: {len(data['voters'])}")
        print(f"Vote transactions: {data['votes']}")
        print(f"For: {data['for']}")
        print(f"Against: {data['against']}")
        print(f"Abstain: {data['abstain']}")
        print(f"Total voting weight: {total}")

        if total:
            participation = (
                (data["for"] + data["against"]) / total
            ) * 100
            print(f"For + Against share: {participation:.2f}%")


if __name__ == "__main__":
    if not GOVERNANCE:
        raise SystemExit("Set GOVERNANCE_ADDRESS first.")

    latest = w3.eth.block_number
    start = max(0, latest - 50000)

    analyze_votes(GOVERNANCE, start, latest)
